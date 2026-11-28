# Implementing Governance and Security Hardening

**Azure RBAC, Azure Policy and Cost Management budgets mapped to the NIST Cybersecurity Framework**

[Watch the 4-minute walkthrough on Loom](https://www.loom.com/share/f1a71965c3be4a1684d708f59747fd54)

![Architecture diagram](screenshots/00-architecture-diagram.png)

## The Business Problem This Lab Solves

When a new team member gets access to a cloud subscription, three things can go wrong fast:

1. **Too much access.** If a junior developer gets the same rights as an admin, one mistake can create, change or delete production resources.
2. **Expensive resources.** Without guardrails, anyone with create rights can spin up a large VM that costs far more than the project needs.
3. **Surprise bills.** If nobody is watching spend, a forgotten resource can run for weeks before anyone notices.

Each of these is a security and cost risk. This lab puts three controls on one resource group so that a new user can look but not touch, only approved VM sizes can be deployed, and the admin gets an email before spending gets out of hand. Each control is put in place, verified in the portal and mapped to a function of the NIST Cybersecurity Framework (CSF).

## How This Lab Solves It

| Business challenge | Solution in this lab | NIST CSF | Proof |
|---|---|---|---|
| Know who has access before granting it | Created a dedicated **Junior Developer** user in Microsoft Entra ID with no access by default | Identify | [IAM role assignments](screenshots/03-rg-iam-role-assignments.png) list Junior Developer as the only non-owner user |
| New users should not be able to change anything | Assigned the built-in **Reader** role to Junior Developer, scoped to the resource group only | Protect | [Create attempt denied](screenshots/05-junior-dev-create-denied.png) with error code **AuthorizationFailed** |
| Stop oversized, costly VMs | Assigned the built-in **Allowed virtual machine size SKUs** policy as **Restrict-VM-Sizes**, allowing only **Standard_B1s** | Protect | [VM validation failed](screenshots/10-vm-validation-failed-policy.png) for Standard_D2nls_v6 with **RequestDisallowedByPolicy** |
| Catch spend before it becomes a surprise bill | Created **Monthly-Lab-Budget** at **$50** with alerts at **80% actual ($40)** and **100% forecasted ($50)** | Detect | [Budget alert conditions](screenshots/12-budget-alert-conditions.png) show both thresholds and an email recipient |
| Someone acts when spend crosses a line | Budget alerts send an email to the admin | Respond | [Budget in place](screenshots/12-budget-alert-conditions.png) with the actual-cost and forecasted alerts set to email the admin |
| Leave no billable resources or unused accounts behind | Deleted the resource group and the Junior Developer user after testing | Recover (cleanup only) | [Resource group deleted](screenshots/13-cleanup-rg-deleted.png), [no longer found](screenshots/14-cleanup-rg-not-found.png) and [user deleted](screenshots/15-cleanup-user-deleted.png) |

**Scope:** 1 resource group in East US, 1 test user, 1 role assignment, 1 policy assignment, 1 budget with 2 alert conditions, and 2 live denial tests. The budget showed $0.00 in spend.

## Tools Used

- Azure Portal
- Microsoft Entra ID (user management)
- Azure role-based access control (RBAC), using the built-in Reader role
- Azure Policy, using the built-in "Allowed virtual machine size SKUs" definition
- Microsoft Cost Management budgets
- A separate browser session, used to test as the Junior Developer user

## Build Walkthrough

### Step 1: Create the resource group

I created the resource group **rg-lab05-gov-timothy** in **East US**. Every control in this lab is scoped to this one group, so nothing affects the rest of the subscription.

![Resource group created](screenshots/01-rg-created.png)

The resource group started empty, with no resources and no deployments.

![Empty resource group overview](screenshots/02-rg-overview-empty.png)

### Step 2: Create the Junior Developer user (Identify)

In Microsoft Entra ID, I created a new user with the display name **Junior Developer**. In Azure, a new user has no access to any resources until a role is assigned. Starting from zero is the safe default.

### Step 3: Assign the Reader role (Protect)

On the resource group, I opened **Access control (IAM)** and assigned the **Reader** role to Junior Developer. The scope is **This resource**, meaning the resource group only, not the whole subscription.

![IAM role assignments showing Owner and Reader](screenshots/03-rg-iam-role-assignments.png)

This screenshot shows the difference between the two accounts:

- My account is **Owner**, inherited from the subscription.
- Junior Developer is **Reader** on this resource group only.

That is least privilege in practice. The new user gets only the access they need to look around and learn.

### Step 4: Test 1, Reader cannot create resources

I signed in as Junior Developer in a separate browser session. The user could open and view the resource group.

![Junior Developer can view the resource group](screenshots/04-junior-dev-sees-rg.png)

I then tried to create a storage account inside the resource group. At **Review + create**, validation failed.

![AuthorizationFailed error](screenshots/05-junior-dev-create-denied.png)

The error code is **AuthorizationFailed**. Azure says the Junior Developer account "does not have authorization to perform action 'Microsoft.Resources/deployments/validate/action'". The Reader role allows viewing but not deploying, so the control worked as intended.

### Step 5: Find the built-in VM size policy (Protect)

In **Policy > Definitions**, I searched for "allowed vir" and selected the built-in **Allowed virtual machine size SKUs** definition. I used a built-in definition instead of writing a custom one.

![Policy definition search](screenshots/06-policy-definition-search.png)

### Step 6: Assign the policy to the resource group

I assigned the policy with these settings:

- **Scope:** Azure subscription 1/rg-lab05-gov-timothy
- **Assignment name:** Restrict-VM-Sizes
- **Version:** 1.\*.\*

![Assign policy basics tab](screenshots/07-policy-assign-basics.png)

On the assignment details page, the **Allowed Size SKUs** parameter is set to `["standard_b1s"]`, and policy enforcement is set to **Default**, which means it is enforced.

![Restrict-VM-Sizes assignment with parameter](screenshots/08-policy-assignment-parameters.png)

The Assignments list confirms that Restrict-VM-Sizes is scoped to the resource group. The other entry, ASC Default, is assigned automatically by Microsoft Defender for Cloud and was not part of this lab.

![Policy assignments list](screenshots/09-policy-assignment-list.png)

### Step 7: Test 2, the policy blocks an oversized VM

Signed in as the Owner, I started creating a VM named `testvmware` in the resource group with the size **Standard_D2nls_v6** (0.1130 USD/hr). At **Review + create**, validation failed.

![VM validation failed by policy](screenshots/10-vm-validation-failed-policy.png)

The error code is **RequestDisallowedByPolicy**: "Resource 'testvmware' was disallowed by policy. Policy(s): Restrict-VM-Sizes".

This test matters because it was run as the **Owner**. RBAC decides who can act, but Azure Policy decides what can be deployed, and it applies even to the highest role. I never clicked Create, so no VM was deployed.

### Step 8: Create the budget (Detect and Respond)

Under the resource group's **Cost Management > Budgets**, I created **Monthly-Lab-Budget**.

![Budget list](screenshots/11-budget-list.png)

| Setting | Value |
|---|---|
| Scope | rg-lab05-gov-timothy (Resource group) |
| Amount | 50.00 USD |
| Period | Resets monthly |
| Alert 1 | Actual cost at 80% ($40) |
| Alert 2 | Forecasted cost at 100% ($50) |
| Alert recipient | My email address |

![Budget alert conditions](screenshots/12-budget-alert-conditions.png)

The two alerts do different jobs:

- **The actual-cost alert** fires after money has already been spent.
- **The forecasted alert** warns when Azure predicts the month will go over budget. That gives earlier notice.

Spending was kept low on purpose, so neither threshold was reached during the lab. The goal was to have the budget and both alerts in place before any real spending happens. A budget only sends alerts. It does not stop or shut down resources.

### Step 9: Clean up

After testing, I deleted the resource group. That also removed the role assignment, the policy assignment and the budget scoped to it.

![Resource group deleted notification](screenshots/13-cleanup-rg-deleted.png)

Reopening the resource group returned **404, Resource group 'rg-lab05-gov-timothy' could not be found**, which confirms the deletion.

![Resource group not found](screenshots/14-cleanup-rg-not-found.png)

Users live in Microsoft Entra ID, not in the resource group, so deleting the group does not remove them. I deleted the **Junior Developer** user separately so no unused test account was left behind.

![Junior Developer user deleted](screenshots/15-cleanup-user-deleted.png)

## Troubleshooting

**Storage account name already taken.** In Test 1, my first storage account name was already in use. Storage account names must be unique across all of Azure, so I added random numbers to the name and continued.

## Skills Demonstrated

- Applying least privilege with Azure RBAC at resource group scope
- Testing access controls from a separate user session, not just configuring them
- Enforcing deployment guardrails with built-in Azure Policy definitions
- Understanding the difference between RBAC (who can act) and Azure Policy (what can be deployed)
- Setting up cost monitoring with actual and forecasted budget alerts
- Mapping cloud controls to the NIST Cybersecurity Framework
- Cleaning up lab resources and test accounts to avoid ongoing cost and leftover access

## What I Would Add Next

- **Test the allowed size.** Run a Standard_B1s VM through Review + create to show the policy allows approved sizes, not just denies others.
- **Use an Azure Monitor action group** with the budget so alerts can trigger automation, such as a runbook that stops VMs, instead of only sending an email.
- **Add Recover.** Practice backup and restore with Azure Backup to cover the Recover function.
- **Rebuild it in Terraform.** Define the role assignment, policy assignment and budget as code so the same governance can be applied to any new resource group.
