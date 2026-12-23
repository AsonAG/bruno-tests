# Ason Payroll API - Bruno collections

Two [Bruno](https://www.usebruno.com/) collections for the [Ason Payroll API](https://docs.asonpayroll.com/api):

| Collection | What it is |
| --- | --- |
| **Quickstart** | a tutorial through a whole month, step by step: tenant, payroll, regulations, company data, employee, entry data, payroll control, payout, documents, the month closed |
| **Explore all Endpoints** | every endpoint of the API Reference with test data of its own, one folder per tag |

## Start

Prerequisites: the [Bruno app](https://www.usebruno.com/downloads) and a sandbox user (register on the sandbox, see the
[Quickstart](https://docs.asonpayroll.com/quickstart) of the docs)

1. Clone the repository:

   ```
   git clone https://github.com/AsonAG/bruno-tests.git
   ```

2. In Bruno choose **Open Collection** and open the folder `Quickstart` or `Explore all Endpoints` - each one is a
   collection of its own.

3. Send **Connect** - no environment needs to be chosen, the sandbox is the default. Bruno opens the login of the
   sandbox: log in with your sandbox user. Bruno keeps the token and refreshes it, there is nothing to copy.

4. Run the collection (Runner), or send the requests one by one.

**Your own instance:** create an environment (copy `sandbox`) with the address of your API as `baseURL` and choose it;
in the collection settings (Auth) set the identity provider (authorization and token URL), the OIDC client and its
callback URL of your instance - talk to Ason for these values. (Bruno does not fill in variables in the login settings,
so they are entered there directly.)

## Quickstart

Steps 1-6 are the [Quickstart](https://docs.asonpayroll.com/quickstart) of the docs, steps 7-15 complete the month.
Every run creates a new tenant: the name of a tenant is unique on the whole server, so it gets the date and time of the
run and a random code (`Acme Group <date time> <code>`). The month is calculated in the background, step 9 waits for it.

## Explore all Endpoints

**Test data:** run this folder first. It creates a tenant of its own (`Explore Endpoints <date time> <code>`) with the
company Acme Ltd, the employee Allen Page and a closed January with its documents. If a step fails, the run stops - the
requests need the whole test data.

**One folder per tag** (Tenants, Employees, Payrolls, ...):

- a read request checks the test data - status and content
- a write request works on an object of its own: Create creates one, Update changes it, Delete deletes it
- three requests show a defined error, because they need more than the test data: `RunTaskAction` (400, only tasks of
  the transmission have an action), `GetUserMembershipInvitation` and `AcceptUserMembershipInvitation` (404, only the
  invited user can use them)
- a request that needs an id of an earlier request says which one to send first, e.g.
  `send Tasks/CreateTask first - createdTaskId not set yet`

**What stays after a run:** the test tenant with its closed January - to look at it in the app. The tenant, user,
membership, invitation, task and webhook the requests create are deleted again; payrolls, divisions, employees and case
values stay, the API does not delete them.

**Red tests:** a few tests are red on purpose, they show a known issue of the API:

| Known issue | Requests |
| --- | --- |
| the answer of an update has `created` 0001-01-01 (a GET shows the right date) | UpdateTenant, UpdatePayroll, UpdateTask, UpdateDivision, UpdateUser, UpdateUserMembership, UpdateWebhook |
| the answer has no tenant id and no names | CreateUserMembership |
| the attachments of a new task are not kept | GetTask, GetTaskAttachment |
| the case change comes without its values, the queries give them | GetCompanyCaseChange, GetEmployeeCaseChange |

## Good to know

* a PUT needs the `id` in the body as well
* an attribute value is JSON in JSON: `"\"Testvalue\""`
* the role of a membership is polymorphic: `"role": { "$type": "Admin" }`
* the scripts run in the safe mode of Bruno (the default)
