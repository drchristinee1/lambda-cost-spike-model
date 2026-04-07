# Lambda Cost Spike Model
This model translates Lambda usage patterns into financial impact — enabling engineers and FinOps teams to understand how architecture decisions affect cost behavior.
A Python-based FinOps model that simulates AWS Lambda cost behavior under normal workloads vs. recursive (runaway) invocation spikes.

---

## 🎯 Why this matters

In serverless environments, cost does not increase linearly — it scales with:

- Invocation volume
- Execution duration
- Memory allocation

A recursive loop or misconfigured trigger can rapidly multiply invocations, creating unexpected cost spikes.

This model helps quantify that risk.

---

## 🧠 What this model demonstrates

This script breaks Lambda cost into core drivers:

### 1. Request Cost
- Based on number of invocations
- $0.20 per 1M requests

### 2. Compute Cost
- Based on:
  - Invocation count
  - Execution duration (ms)
  - Memory (MB)
- Converted into GB-seconds

### 3. Total Cost
Total Cost = Request Cost + Compute Cost


### 4. Unit Economics
Cost per Invocation = Total Cost / Number of Invocations

---

## ⚠️ Spike Scenario Modeled

The model compares:

- ✅ Normal workload  
- 🚨 Recursive spike workload  

And calculates:

- Extra invocations  
- Extra cost  
- % increase in cost  

---

## 📊 Example Output
Total Cost ($): 0.202083
Cost per Invocation ($): 0.0000002021

SPIKE IMPACT

Extra Invocations: 510,000
Extra Cost ($): 0.103063
Cost Increase (%): 104.08%

---

## 🚀 How to Run

```bash
python3 recursive_lambda_cost_spike_model.py

You will be prompted to enter:

Normal number of invocations
Average duration (ms)
Memory allocation (MB)
Spike invocation count

The model will output:

Total cost
Cost per invocation
Cost per 1,000 invocations
Spike impact analysis

💡 Key Insight

A small increase in invocation count can:

Double total cost
Inflate unit cost
Create financial risk if unnoticed

This is especially critical in:

Event-driven architectures
Recursive Lambda triggers
High-scale API workloads
🧱 FinOps Perspective

This model supports:

Cost driver analysis
Unit economics modeling
Early detection of runaway workloads
Better engineering-finance alignment


---

```markdown
## 📌 Future Enhancements

- Integrate with AWS CUR for real data input  
- Add visualization (cost vs invocation growth)  
- Extend to DynamoDB and API Gateway cost models  
👩🏽‍💻 Author

Dr. Christine Oji
Cloud FinOps Leader | AWS Cost Optimization | Unit Economics | FinOps Engineering
