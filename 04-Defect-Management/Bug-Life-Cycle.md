# Bug Life Cycle – E-commerce Application

## 1. Introduction

The Bug Life Cycle describes the different stages a defect goes through, from identification by a QA tester until it is closed.

## 2. Bug Life Cycle Stages

| Stage | Description |
|---|---|
| New | QA identifies and reports a defect. |
| Assigned | The defect is assigned to a developer. |
| Open | The developer starts investigating the defect. |
| In Progress | The developer works on fixing the defect. |
| Fixed | The developer completes the fix. |
| Ready for Retest | The fix is available in the QA environment. |
| Retest | QA verifies the fix using the original failed steps. |
| Verified | QA confirms that the defect is fixed. |
| Closed | The defect is closed after successful verification. |
| Reopened | QA finds that the issue still exists or has reoccurred. |

## 3. Example Scenario

**Defect:** Order confirmation is displayed even when payment fails.

1. QA identifies the issue and reports it as **New**.
2. The defect is assigned to a developer.
3. Developer investigates and moves it to **In Progress**.
4. Developer fixes the payment validation issue.
5. The defect moves to **Ready for Retest**.
6. QA retests the failed payment scenario.
7. If the issue is resolved, QA marks it **Verified** and then **Closed**.
8. If the issue still exists, QA **Reopens** it with updated evidence.

## 4. Important QA Responsibilities

- Report defects with clear steps to reproduce.
- Provide expected and actual results.
- Assign appropriate severity and priority.
- Attach relevant evidence.
- Retest fixes in the correct environment.
- Perform regression testing where required.
- Reopen defects when the issue persists.
- Maintain accurate defect status.

## 5. Key Considerations

- A defect marked Fixed is not automatically Closed.
- QA verification is required before closure.
- Reopened defects should include updated observations and evidence.
- Defect status transitions may vary depending on the organization's workflow.

## 6. Conclusion

Effective defect life cycle management improves communication between QA and development teams, supports defect tracking, and helps maintain product quality.

*Note: This is a sample workflow for portfolio demonstration. Actual defect workflows may differ across organizations.*
