# SOLUTION.md — Lab M6.03: Build Dashboard for Web Tier Health

**Name:** Hafiz Abdul Quddus
**Date:** 12-08-2026
**AWS Region:** `us-east-1`
**Dashboard:** `WebTierMonitoring`
**Status:** Completed

---

## 1. Solution Overview

This lab implemented an Amazon CloudWatch dashboard for monitoring the health of a web tier consisting of an Amazon EC2 instance, a Flask application, the CloudWatch Agent, an Application Load Balancer (ALB), and an ALB target group.

The completed dashboard provides an at-a-glance view of the four Golden Signals and the underlying EC2 resource health:

- **Traffic** — ALB request count / request rate
- **Errors** — HTTP 5XX error rate using CloudWatch metric math
- **Latency** — ALB target response-time percentiles (P50, P95, P99)
- **Saturation** — healthy/unhealthy ALB target count
- **CPU** — EC2 `CPUUtilization`
- **Memory** — CloudWatch Agent `mem_used_percent`
- **Network** — EC2 `NetworkIn` and `NetworkOut`
- **Disk** — CloudWatch Agent `disk_used_percent`
- **Correlation view** — latency, traffic, errors, and CPU on the same timeline

The optional advanced features were also incorporated into the dashboard configuration:

- A **vertical deployment annotation** on the CPU chart
- A **CloudWatch metric math expression** for 5XX error rate

---

## 2. Final Repository Structure

```text
ce-lab-web-tier-dashboard/
├── README.md
├── SOLUTION.md
├── config/
│   ├── dashboard.json
│   ├── widgets.md
│   └── design-decisions.md
├── screenshots/
│   ├── 01-full-dashboard.png
│   ├── 02-golden-signals.png
│   ├── 03-resource-utilization.png
│   └── 04-correlation-view.png
└── docs/
    ├── dashboard-guide.md
    └── troubleshooting.md
```

---

## 3. Environment Used

The lab reused the monitoring EC2 environment from the previous observability labs.

| Resource                  | Value                                          |
| ------------------------- | ---------------------------------------------- |
| AWS Region                | `us-east-1`                                  |
| EC2 Instance              | `i-0e9b9ed703a11b073`                        |
| VPC                       | `vpc-07f871bea1bffca5f`                      |
| Existing subnet           | `subnet-0af6a5f4a9dcc607d` — `us-east-1c` |
| Second subnet             | `subnet-00167b23229f5df22` — `us-east-1a` |
| Instance security group   | `sg-0d97643726a591914`                       |
| ALB security group        | `sg-0a7966c1f8b53bef5`                       |
| Target group              | `logging-lab-tg`                             |
| Application Load Balancer | `logging-lab-alb`                            |
| Application port          | `5000`                                       |
| ALB listener port         | `80`                                         |
| Health-check path         | `/health`                                    |
| Dashboard name            | `WebTierMonitoring`                          |

---

# Part A — Verify and Run the Application

## 4. Confirm the Web Application

Before configuring the load balancer, the application must be running because the target group health check calls `/health` on port `5000`.

The application was started persistently so that it continued running after the SSH session ended:

```bash
cd ~/app
nohup python3 server.py > app.log 2>&1 &
disown
```

Verification:

```bash
curl -i http://localhost:5000/health
```

Successful response:

```text
HTTP/1.1 200 OK
```

```json
{"status":"healthy"}
```

The application log confirmed that Flask was listening on all interfaces:

```text
Running on all addresses (0.0.0.0)
Running on http://127.0.0.1:5000
Running on http://172.31.23.214:5000
```

This was important because an application bound only to `127.0.0.1` would not be reachable by the ALB.

---

# Part B — Application Load Balancer Setup

## 5. Identify the EC2 Instance and VPC

```bash
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
            "Name=tag:Name,Values=logging-lab" \
  --query 'Reservations[0].Instances[0].InstanceId' \
  --output text)

VPC_ID=$(aws ec2 describe-instances \
  --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].VpcId' \
  --output text)
```

For this implementation:

```text
INSTANCE_ID=i-0e9b9ed703a11b073
VPC_ID=vpc-07f871bea1bffca5f
```

---

## 6. Select Two Subnets in Different Availability Zones

An Application Load Balancer requires at least two subnets in different Availability Zones.

The VPC contained these two suitable subnets:

```text
subnet-0af6a5f4a9dcc607d   us-east-1c   172.31.16.0/20
subnet-00167b23229f5df22   us-east-1a   172.31.32.0/20
```

The variable was set as:

```bash
export SUBNET_IDS="subnet-0af6a5f4a9dcc607d subnet-00167b23229f5df22"
```

---

## 7. Configure Security Groups

The ALB security group allows inbound HTTP traffic on port `80`.

The EC2 instance security group allows the ALB security group to connect to the Flask application on port `5000`.

The instance-side rule was verified with:

```bash
aws ec2 describe-security-group-rules \
  --filters "Name=group-id,Values=$INSTANCE_SG_ID" \
  --query 'SecurityGroupRules[*].[SecurityGroupRuleId,IpProtocol,FromPort,ToPort,ReferencedGroupInfo.GroupId,CidrIpv4]' \
  --output table
```

The required rule was present:

```text
TCP 5000 -> source security group sg-0a7966c1f8b53bef5
```

This permits only the ALB security group to access the application port rather than exposing port `5000` directly to the internet.

---

## 8. Create and Register the Target Group

The target group was configured to forward HTTP traffic to port `5000` and use the application's `/health` endpoint.

```bash
TG_ARN=$(aws elbv2 create-target-group \
  --name logging-lab-tg \
  --protocol HTTP \
  --port 5000 \
  --vpc-id "$VPC_ID" \
  --health-check-path /health \
  --target-type instance \
  --query 'TargetGroups[0].TargetGroupArn' \
  --output text)
```

Register the EC2 instance:

```bash
aws elbv2 register-targets \
  --target-group-arn "$TG_ARN" \
  --targets Id="$INSTANCE_ID",Port=5000
```

Target-health verification:

```bash
aws elbv2 describe-target-health \
  --target-group-arn "$TG_ARN" \
  --query 'TargetHealthDescriptions[*].[Target.Id,Target.Port,TargetHealth.State,TargetHealth.Reason]' \
  --output table
```

Final result:

```text
i-0e9b9ed703a11b073   5000   healthy
```

---

## 9. Create the Application Load Balancer and Listener

```bash
ALB_ARN=$(aws elbv2 create-load-balancer \
  --name logging-lab-alb \
  --subnets $SUBNET_IDS \
  --security-groups "$ALB_SG_ID" \
  --query 'LoadBalancers[0].LoadBalancerArn' \
  --output text)
```

Create an HTTP listener on port `80` that forwards to the target group:

```bash
aws elbv2 create-listener \
  --load-balancer-arn "$ALB_ARN" \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn="$TG_ARN"
```

The ALB DNS name was retrieved with:

```bash
ALB_DNS=$(aws elbv2 describe-load-balancers \
  --load-balancer-arns "$ALB_ARN" \
  --query 'LoadBalancers[0].DNSName' \
  --output text)

echo "$ALB_DNS"
```

Observed DNS name:

```text
logging-lab-alb-1433598157.us-east-1.elb.amazonaws.com
```

Health test through the load balancer:

```bash
curl "http://$ALB_DNS/health"
```

Successful result:

```json
{"status":"healthy"}
```

---

# Part C — CloudWatch Metric Dimensions

## 10. Derive the ALB and Target Group Dimensions

CloudWatch `AWS/ApplicationELB` widgets require dimension values rather than complete ARNs.

```bash
LB_DIMENSION="${ALB_ARN#*loadbalancer/}"
TG_DIMENSION="${TG_ARN##*:}"
```

The resulting values used by the dashboard were in this form:

```text
LB_DIMENSION=app/logging-lab-alb/5c828d67d52270f8
TG_DIMENSION=targetgroup/logging-lab-tg/e1a0276df7c0897c
```

The EC2 and CWAgent widgets used:

```text
INSTANCE_ID=i-0e9b9ed703a11b073
```

---

# Part D — Build the CloudWatch Dashboard

## 11. Dashboard Layout

The dashboard was designed as a 24-column CloudWatch grid with five logical sections.

### Section 1 — Header and KPI Tiles

Four `singleValue` widgets provide immediate status:

- Current request rate
- Error rate percentage
- P95 latency
- Healthy target count

### Section 2 — Golden Signals

The Golden Signals section contains:

- **Traffic** — `RequestCount`
- **Errors** — calculated 5XX error rate
- **Latency** — `TargetResponseTime` using P50, P95, and P99
- **Saturation** — `HealthyHostCount` and `UnHealthyHostCount`

### Section 3 — EC2 Resource Utilization

The resource row contains:

- CPU utilization
- Memory utilization
- Network In/Out
- Disk utilization

### Section 4 — Correlation View

The wide correlation chart overlays:

- P95 latency
- Request count
- 5XX errors
- CPU utilization

This makes it easier to determine whether a traffic spike is associated with increased CPU, errors, or latency.

---

## 12. Substitute Real Resource Dimensions

The initial JSON contained placeholders:

```text
YOUR_LB_DIMENSION
YOUR_TARGETGROUP_DIMENSION
YOUR_INSTANCE_ID
```

They were replaced with the real values:

```bash
sed -i \
  "s|YOUR_LB_DIMENSION|$LB_DIMENSION|g;
   s|YOUR_TARGETGROUP_DIMENSION|$TG_DIMENSION|g;
   s|YOUR_INSTANCE_ID|$INSTANCE_ID|g" \
  dashboard.json
```

Validation:

```bash
grep -n 'YOUR_' dashboard.json || echo "All placeholders replaced"
```

JSON syntax was checked with:

```bash
jq empty dashboard.json && echo "JSON syntax OK"
```

The complete dashboard contains 17 widgets:

```bash
jq '.widgets | length' dashboard.json
```

Expected result:

```text
17
```

---

## 13. Validate InstanceId Values as JSON Strings

A CloudWatch dashboard validation error initially reported:

```text
Invalid metric field type, only "String" type is allowed
```

The errors pointed to the fourth element of the EC2/CWAgent metric arrays, which is the `InstanceId` dimension value.

The affected widgets were:

- CPU
- Memory
- Network In
- Network Out
- Disk
- CPU in the correlation view

The fields were explicitly repaired as JSON strings with `jq --arg`:

```bash
jq --arg iid "$INSTANCE_ID" '
  .widgets[11].properties.metrics[0][3] = $iid |
  .widgets[12].properties.metrics[0][3] = $iid |
  .widgets[13].properties.metrics[0][3] = $iid |
  .widgets[13].properties.metrics[1][3] = $iid |
  .widgets[14].properties.metrics[0][3] = $iid |
  .widgets[16].properties.metrics[3][3] = $iid
' dashboard.json > dashboard.fixed.json
```

Then:

```bash
mv dashboard.fixed.json dashboard.json
```

This ensured the dimension values were proper JSON strings.

---

## 14. Create / Update the CloudWatch Dashboard

```bash
aws cloudwatch put-dashboard \
  --dashboard-name WebTierMonitoring \
  --dashboard-body file://dashboard.json
```

Verification:

```bash
aws cloudwatch list-dashboards
```

The dashboard was then opened from:

```text
AWS Console -> CloudWatch -> Dashboards -> WebTierMonitoring
```

---

# Part E — Advanced Features

## 15. Deployment Annotation

The CPU Utilization widget already had an 80% horizontal warning line. A vertical deployment marker was added to correlate infrastructure/application changes with metric changes.

Example configuration:

```json
"annotations": {
  "horizontal": [
    {
      "value": 80,
      "label": "Warning",
      "fill": "above",
      "color": "#ff7f0e"
    }
  ],
  "vertical": [
    {
      "label": "Deployment",
      "value": "2026-08-12T15:00:00Z",
      "color": "#00ff00"
    }
  ]
}
```

This allows CPU changes to be visually compared with a known deployment point.

---

## 16. Metric Math Error Rate

The Golden Signals error widget was enhanced to calculate the HTTP 5XX percentage instead of plotting raw counts on the same axis.

The two source metrics are hidden and assigned IDs:

```json
[
  "AWS/ApplicationELB",
  "HTTPCode_Target_5XX_Count",
  "LoadBalancer",
  "<LB_DIMENSION>",
  {"id":"m1","visible":false,"stat":"Sum"}
]
```

```json
[
  ".",
  "RequestCount",
  "LoadBalancer",
  "<LB_DIMENSION>",
  {"id":"m2","visible":false,"stat":"Sum"}
]
```

The displayed expression is:

```json
{
  "expression": "(m1/m2)*100",
  "label": "Error Rate %",
  "id": "e1"
}
```

The calculation is:

```text
Error Rate (%) = (5XX responses / total requests) × 100
```

This makes the error signal easier to interpret than raw counts alone.

---

# Part F — Generate Traffic and Validate Metrics

## 17. Generate Traffic Through the ALB

ALB metrics only appear when traffic passes through the load balancer. Requests sent directly to `localhost:5000` do not increment `AWS/ApplicationELB` metrics.

Normal traffic was generated with:

```bash
for i in {1..100}; do
  curl -s "http://$ALB_DNS/" > /dev/null
done
```

Order traffic was generated with:

```bash
for i in {1..20}; do
  curl -s -X POST "http://$ALB_DNS/order" \
    -H "Content-Type: application/json" \
    -d '{"amount":99.99,"items":3,"user_id":"user-123"}' \
    > /dev/null
done
```

The dashboard was then used to compare traffic, latency, CPU, errors, and target health on the same time range.

---

# Part G — Screenshot Evidence

## 18. Full Dashboard

The full CloudWatch dashboard demonstrates the overall hierarchy and all monitoring sections.

![Full Web Tier Monitoring Dashboard](screenshots/01-full-dashboard.png)

---

## 19. Golden Signals

This screenshot shows the core web-tier signals: traffic, errors, latency, and saturation/target health.

![Golden Signals](screenshots/02-golden-signals.png)

---

## 20. EC2 Resource Utilization

This screenshot shows CPU, memory, network, and disk utilization for the monitored EC2 instance.

![EC2 Resource Utilization](screenshots/03-resource-utilization.png)

---

## 21. Correlation View

This screenshot shows the combined correlation view used for root-cause analysis.

![Correlation View](screenshots/04-correction-view.png)

---

# Part H — Problems Encountered and Solutions

## 22. Troubleshooting Summary

| Problem                                                                                            | Cause                                                                             | Resolution                                                                                                |
| -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `curl localhost:5000` failed                                                                     | Flask application was not running                                                 | Started the app and later used`nohup ... & disown` so it survived SSH disconnects                       |
| `cd app` returned `No such file or directory`                                                  | Application directory was not present on the current EC2 filesystem at that time  | Located the application in the local lab repository and ensured`~/app` existed on EC2 before continuing |
| `pip3: command not found`                                                                        | `python3-pip` was not installed on Amazon Linux 2023                            | Installed pip and then installed`app/requirements.txt` dependencies                                     |
| ALB creation failed:`At least two subnets in two different Availability Zones must be specified` | Only one subnet ID was supplied                                                   | Discovered and used subnets in`us-east-1c` and `us-east-1a`                                           |
| `InvalidSubnet.Conflict` when creating `172.31.32.0/20`                                        | That CIDR already belonged to an existing subnet                                  | Reused the existing subnet`subnet-00167b23229f5df22` instead of creating another                        |
| Target group stayed`unhealthy`                                                                   | Health checks could not initially get a valid response                            | Verified port`5000`, `/health`, SG rule, and restarted Flask persistently                             |
| `InvalidPermission.Duplicate` for port 5000                                                      | ALB-to-instance SG rule already existed                                           | Verified the existing rule instead of adding a duplicate                                                  |
| ALB returned`502 Bad Gateway`                                                                    | Flask process had stopped between SSH sessions                                    | Restarted with`nohup python3 server.py > app.log 2>&1 &` and verified health checks in `app.log`      |
| `PutDashboard` returned six `Invalid metric field type` errors                                 | EC2/CWAgent`InstanceId` dimension values were not being treated as JSON strings | Replaced the six values using`jq --arg`                                                                 |
| `dashboard.json` became empty                                                                    | The working file was accidentally cleared during editing                          | Recreated/restored the complete dashboard JSON and validated it with`jq` before pushing                 |

---

# Part I — Reflection Questions

## 23. Why show P95 instead of average latency?

Average latency can hide a poor experience affecting a smaller but significant group of users. P95 shows the latency below which 95% of requests complete, making slow-tail behavior much more visible. It is therefore more useful for detecting user-experience degradation than a simple average.

---

## 24. What correlation patterns indicate problems?

Useful patterns include:

- **High request rate + high CPU + increasing latency** — the instance may be approaching capacity.
- **Normal traffic + high latency** — the application, database, dependency, or network may be slow even without increased demand.
- **High 5XX error rate + falling healthy target count** — one or more targets may be failing.
- **High disk or memory usage + increasing latency/errors** — resource pressure may be affecting the application.
- **Latency increase immediately after a deployment marker** — the deployment should be investigated as a possible cause.

The correlation view reduces the need to switch between separate dashboards while performing first-pass root-cause analysis.

---

## 25. Why group related metrics?

Grouping metrics by purpose speeds up interpretation. Golden Signals answer whether users are experiencing a problem, while the resource section helps explain why it may be happening. A clear hierarchy reduces cognitive load and improves incident response.

---

## 26. How many metrics is too many on one dashboard?

There is no single fixed number, but a dashboard becomes less effective when operators cannot quickly identify the most important signals. The primary dashboard should contain only the metrics needed for rapid health assessment and initial diagnosis. Less frequently used or highly detailed metrics can be moved to drill-down dashboards.

For this lab, the dashboard keeps the most important KPIs at the top, Golden Signals in the middle, resource metrics below, and one correlation chart for diagnosis.

---

## 27. When should multiple dashboards be created?

Multiple dashboards are useful when different audiences or operational goals need different levels of detail. Examples include:

- Executive/service-health dashboard
- Operations/on-call dashboard
- EC2 infrastructure dashboard
- Application performance dashboard
- Database dashboard
- Security dashboard
- Detailed incident/drill-down dashboard

The top-level dashboard should remain concise and link operators to more detailed views when necessary.

---

# Part J — Final Verification Checklist

- [X] EC2 application runs on port `5000`.
- [X] `/health` returns HTTP `200`.
- [X] Application runs persistently using `nohup`.
- [X] CloudWatch Agent is available for memory and disk metrics.
- [X] ALB security group allows inbound HTTP on port `80`.
- [X] EC2 security group allows port `5000` from the ALB security group.
- [X] Two ALB subnets are configured in different Availability Zones.
- [X] Target group uses `/health` and port `5000`.
- [X] EC2 target reached `healthy` state.
- [X] ALB listener forwards HTTP port `80` to the target group.
- [X] ALB `/health` request returns `{"status":"healthy"}`.
- [X] Load balancer and target-group CloudWatch dimensions were derived from their ARNs.
- [X] EC2/CWAgent widgets use the correct `InstanceId` dimension.
- [X] Dashboard JSON contains 17 widgets.
- [X] JSON syntax validated with `jq`.
- [X] Dashboard created/updated with `aws cloudwatch put-dashboard`.
- [X] Golden Signals are represented.
- [X] EC2 resource utilization section is represented.
- [X] Correlation view is represented.
- [X] Deployment annotation added.
- [X] Metric-math error-rate expression added.
- [X] Traffic generated through the ALB to populate ALB metrics.
- [X] Required screenshots are included in `screenshots/`.

---

# Part K — Result

The Web Tier Health dashboard was successfully designed to provide both service-level and infrastructure-level visibility in a single CloudWatch view.

The solution meets the core lab goals by presenting the Golden Signals, using multiple visualization types, organizing metrics into a clear hierarchy, and providing a correlation view for root-cause analysis. The optional deployment annotation and metric-math error-rate calculation add additional operational context and improve the usefulness of the dashboard during troubleshooting.

The completed dashboard configuration is stored in:

```text
config/dashboard.json
```

and the supporting evidence is stored under:

```text
screenshots/
```

The resulting repository provides a reproducible and documented monitoring solution for the web tier.

---

## Optional Cleanup

After the lab is fully submitted and only if the resources are no longer required by later labs:

```bash
aws cloudwatch delete-dashboards \
  --dashboard-names WebTierMonitoring
```

Delete the ALB first:

```bash
aws elbv2 delete-load-balancer \
  --load-balancer-arn "$ALB_ARN"

aws elbv2 wait load-balancers-deleted \
  --load-balancer-arns "$ALB_ARN"
```

Then delete the target group:

```bash
aws elbv2 delete-target-group \
  --target-group-arn "$TG_ARN"
```

Revoke the ALB-to-instance security-group rule before deleting the ALB security group:

```bash
aws ec2 revoke-security-group-ingress \
  --group-id "$INSTANCE_SG_ID" \
  --protocol tcp \
  --port 5000 \
  --source-group "$ALB_SG_ID"

aws ec2 delete-security-group \
  --group-id "$ALB_SG_ID"
```

> Do not remove the EC2 instance, IAM role, CloudWatch Agent, or log resources if they are needed for the next lab.
