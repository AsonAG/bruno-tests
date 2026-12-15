# Ason Payroll API - Bruno tests

A [Bruno](https://www.usebruno.com/) collection with one request per endpoint of the
[API Reference](https://docs.asonpayroll.com/api) of the docs, one folder per tag. Only endpoints Ason offers - no
request and no script uses anything outside the API Reference.

## Start in the Bruno app

Prerequisites: the [Bruno app](https://www.usebruno.com/downloads) and a sandbox user (register on the sandbox, see the
[Quickstart](https://docs.asonpayroll.com/quickstart) of the docs)

1. Clone the repository and open the folder in Bruno (Open Collection):

   ```
   git clone https://github.com/AsonAG/bruno-tests.git
   ```

2. Send **Connect** (or run the whole collection) - no environment needs to be chosen, the sandbox is the default. Bruno opens the login of the sandbox - log in with your sandbox
   user. Bruno keeps the token and refreshes it, there is nothing to copy or configure.

3. New to Ason? Run the folder **Quickstart** - a tutorial through a whole month: a new tenant with company and
   employee, the month calculated, the payroll control, the payout, the month closed and its documents.

4. Run the folder **Explore Endpoints** (Runner) - its first folder **Test data** creates a tenant with test data of
   its own, then every endpoint is called with it and checked: status and content. To send a single request on its
   own, run the folder **Test data** once first.

**Your own instance:** create an environment (copy `sandbox`) with the address of your API as `baseURL` and choose it;
in the collection settings (Auth) set the identity provider (authorization and token URL), the OIDC client and its
callback URL of your instance - talk to Ason for these values. (Bruno does not fill in variables in the login settings,
so they are entered there directly.)

## What a run does

| Folder | What it does |
| --- | --- |
| Connect | logs in |
| Quickstart | a tutorial through a whole month: the 6 steps of the [Quickstart](https://docs.asonpayroll.com/quickstart) of the docs (tenant, payroll, regulations, company data, employee, entry data), then the missing accounts completed, the month calculated, the payroll control, the payout, the documents generated, the month closed, its documents, the payslip and the payment file. Every run creates a new tenant: the name of a tenant is unique on the whole server, so it gets the date and time of the run and a random code |
| Explore Endpoints | every endpoint of the API Reference, one folder per tag, with test data of its own |

### Explore Endpoints

**Test data:** 12 steps create what the requests need - the data of the Quickstart: a tenant of its own
(`Explore Endpoints <date time> <code>`), the company Acme Ltd, the employee Allen Page and a closed January with its
documents. The last step finds the ids of the documents, case values, case changes and the report. If a step fails,
the run stops - the requests need the whole test data.

**One folder per tag** (Tenants, Employees, Payrolls, ... in the order of the API Reference):

- a read request checks the test data - status and content, e.g. the net wage of Allen Page or the documents of
  January
- a write request works on an object of its own: Create creates one, Update changes it, Delete deletes it. After a
  change a script reads the server again and the test checks it (e.g. after a Delete: the object is gone)
- where the API answers with a defined error, the test checks that error (e.g. `RunTaskAction` on a task of the API:
  400)
- no request may answer with a server error (5xx) - a test of the collection

**Missing ids:** a request that needs an id of the test data or of an earlier request says which one to send first,
e.g. `send Tasks/CreateTask first - createdTaskId not set yet`.

**What stays after a run:** the test tenant with its closed January - to look at it in the app. The tenant, user,
membership, invitation, task and webhook the requests create are deleted again; payrolls, divisions, employees and case
values stay, the API does not delete them (see the [release notes](https://docs.asonpayroll.com/release-notes): such
data is corrected, not deleted). The tenant of the Quickstart (`Acme Group <date time> <code>`) stays as well.

## Structure

| File | |
| --- | --- |
| `collection.bru` | login (OAuth2 with PKCE, sandbox), the address of the sandbox as default, the test "no server error" |
| `environments/sandbox.bru` | the address of the sandbox as an environment - copy it for your own instance |
| `Connect/` | the first request - it triggers the login |
| `Quickstart/` | the tutorial through a whole month |
| `Explore Endpoints/Test data/` | the test data of Explore Endpoints |
| `Explore Endpoints/<Tag>/*.bru` | one request per endpoint, named like the operation in the API Reference |

The scripts run in the safe mode of Bruno (the default): calls of their own go through `bru.sendRequest` with the token
of the login, no npm modules, no files.

**Bruno CLI:** a folder with subfolders runs with `-r`, e.g. `bru run "Explore Endpoints" -r`. The CLI can not do the
login of the sandbox (authorization code with PKCE) - it runs against an instance without login, e.g. a local backend.

## Findings in the backend

Tests that fail on purpose - each one shows a finding:

| Finding | Failing tests |
| --- | --- |
| The answer of an update has `created` 0001-01-01 instead of the date of creation (the server keeps the right date, a GET shows it) | `keeps its creation date` of UpdateTenant, UpdatePayroll, UpdateTask, UpdateDivision, UpdateUser, UpdateUserMembership, UpdateWebhook |
| The answer of `CreateUserMembership` has the tenant 00000000-... and no names | CreateUserMembership |
| `CreateTask` does not keep the attachments of the task | GetTask, GetTaskAttachment |
| `GetCompanyCaseChange` and `GetEmployeeCaseChange` give the change without its values - the queries give them | GetCompanyCaseChange, GetEmployeeCaseChange |
| The closing does not store the posting document: the summary of a closed month has no `AccountingDocument` | Tenants/ExecuteQuery |

More findings:

| Finding | Effect |
| --- | --- |
| `cases/values/time` and `cases/values/count` of a payroll without `caseType` and `caseFieldNames` | 500 "Case value cache is not loaded" |
| `DELETE tenants/{id}` is slow | 33 DELETE statements over JOINs instead of over the TenantId, plus five retries on timeout |
| 500 instead of 404 for an unknown id | `ArgumentOutOfRangeException` reaches the client |
| An employee leaves the division of the payroll in the open month | `QueryPeriodControlling`: 500 KeyNotFoundException, the month stays in "Processing" |
| `CH.AccountingDataKMU` has no accounts for the wage types 5100, 5110, 9544 and 9562 | the posting document has an error, the month can not be closed until the accounts are set - the Quickstart sets them in step 7, the test data in step 7 |

Undocumented properties of the API:

* a PUT needs the `id` in the body as well
* an attribute value is JSON in JSON: `"\"Testvalue\""`
* the role of a membership is polymorphic: `"role": { "$type": "Admin" }`
