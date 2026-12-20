# Project Module

Creating, deleting and archiving a project as a provider employee. Admin and employee use the same controller and rules; the only difference is that the employee's `provider_id` is set from the account.

## Common preconditions

- Logged in as a provider employee with the `add_projects` permission, on the demo environment (`POST /provider/login`).
- A fixed test client that belongs to the employee's provider, created once by hand with the tester's own email and phone (creating a client sends a real SMS and email). Its id is `TEST_CLIENT_ID` in `.env`.
- A fixed test PMO, created once (an employee can only upgrade a guard to PMO, and the upgrade cannot be undone). Its id is `TEST_PMO_ID` in `.env`.
- The `notify_guards` box stays unchecked in every case: it sends notifications to real guards.
- Every project name starts with `QA Project` and carries a timestamp, so names never repeat and test projects can be found together.
- Cleanup: every project a case creates is deleted at the end of the case, once (a second delete restores it, see P-27). **Temporary decision:** while the first automated tests are being written, created projects are kept on the demo for inspection, and are removed together later by their `QA Project` name.

## Summary

### Valid: the system must accept

| ID | Title | Priority | Automation |
|---|---|---|---|
| P-01 | Create a project starting tomorrow | High | Automate (UI) |
| P-02 | Create a project starting today | High | Automate (API) |
| P-03 | New project appears in the projects list | High | Automate (UI) |
| P-04 | Provider field is hidden for the employee | Low | Manual |
| P-05 | Both payment statuses are accepted | Low | Manual |
| P-06 | English name of exactly 255 characters is accepted | Medium | Automate (API) |
| P-07 | One guard is accepted | Medium | Automate (API) |
| P-08 | Assign a free PMO | Medium | Manual |
| P-09 | Assign a PMO busy on dates that do not overlap | Low | Manual |
| P-10 | Delete a project with no contracts | High | Automate (API) |
| P-11 | Archive and restore an ended project | Low | Manual |

### Invalid: the system must reject

| ID | Title | Priority | Automation |
|---|---|---|---|
| P-12 | Empty form shows an error under each required field | Medium | Automate (UI) |
| P-13 | Duplicate Arabic name | High | Automate (API) |
| P-14 | Duplicate English name | High | Automate (API) |
| P-15 | English name of 256 characters | Medium | Automate (API) |
| P-16 | Arabic description of 256 characters | Medium | Automate (API) |
| P-17 | Start date in the past | High | Automate (API) |
| P-18 | End date equal to start date | High | Automate (API) |
| P-19 | End date before start date | High | Automate (API) |
| P-20 | Zero guards | Medium | Automate (API) |
| P-21 | Guard count with a fraction | Medium | Waiting |
| P-22 | Another provider's id in the request | High | Automate (API) |
| P-23 | Client of another provider | High | Waiting |
| P-24 | Employee without `add_projects` | High | Waiting |
| P-25 | PMO busy on overlapping dates | Medium | Manual |
| P-26 | Delete a project with an active contract | High | Waiting |
| P-27 | Delete the same project twice | Medium | Waiting |
| P-28 | Archive a project that has not ended | Low | Automate (API) |

Totals: 11 valid, 17 invalid. 3 Automate (UI) (P-01 and P-03 share one test), 14 Automate (API), 6 Manual, 5 Waiting.

## Create request

`POST /provider/projects`, sent as a form with the CSRF `_token`. On success the response redirects to `/provider/projects/{id}/edit`, which gives the project id.

| Field | Required | Rule |
|---|---|---|
| `name_ar` | Yes | string, max 255, unique |
| `name_en` | Yes | string, max 255, unique |
| `description_ar` | Yes | string, max 255 |
| `description_en` | Yes | string, max 255 |
| `client_id` | Yes | must exist |
| `start_date` | Yes | `YYYY-MM-DD`, today or later |
| `end_date` | Yes | `YYYY-MM-DD`, after `start_date` |
| `guards` | Yes | numeric, min 1 |
| `payment_status` | Yes | `1` Unpaid, `2` Paid |
| `pmo_id` or `pmo_ids` | No | one PMO only |
| `notify_guards` | No | never sent by tests |

`provider_id` is not sent: it is set from the employee's account (see P-22). The status is not sent: it is derived from `start_date`.

Source: `routes/employee.php`, `ProjectRequest::rules()`, `Admin/ProjectController::store()`, `admin/projects/_form.blade.php`, `PaymentStatusEnum`.

---

## Valid cases

### P-01 Create a project starting tomorrow
- **Priority:** High
- **Test data:** names `QA Project <timestamp>` (English and Arabic), both descriptions filled, the test client, start date tomorrow, end date one month later, 1 guard, payment status Unpaid.
- **Steps:**
  1. Open the create project page.
  2. Fill the fields with the test data.
  3. Save.
- **Expected result:** the message `Added Successfully` appears, the page moves to the project's edit page, and the project status is Upcoming.
- **Automation:** Automate (UI). Runs on every release, fixed result, blocks daily work if broken, cheap to set up and delete.
- **Automated by:** —
- **Source:** `Admin/ProjectController::store()` (status from start date).

### P-02 Create a project starting today
- **Priority:** High
- **Test data:** as P-01, start date today.
- **Steps:**
  1. Send the create request with the test data.
- **Expected result:** the project is saved with status Active.
- **Automation:** Automate (API). Same reasons as P-01; the screen adds nothing.
- **Automated by:** —
- **Source:** `Admin/ProjectController::store()`.

### P-03 New project appears in the projects list
- **Priority:** High
- **Preconditions:** P-01 completed.
- **Steps:**
  1. Open the projects list.
- **Expected result:** the project is listed with its name and status.
- **Automation:** Automate (UI), in the same test as P-01.
- **Automated by:** —
- **Source:** projects list page (Livewire `admin.project`).

### P-04 Provider field is hidden for the employee
- **Priority:** Low
- **Steps:**
  1. Open the create project page.
- **Expected result:** there is no Provider field, and a saved project belongs to the employee's provider.
- **Automation:** Manual. Question 1: it changes only if someone edits the form.
- **Source:** `admin/projects/_form.blade.php` (`@if(auth('admin')->check())`).

### P-05 Both payment statuses are accepted
- **Priority:** Low
- **Steps:**
  1. Create one project with Unpaid and one with Paid.
- **Expected result:** both are saved with their status.
- **Automation:** Manual. Question 3: a failure does not stop daily work.
- **Source:** `PaymentStatusEnum` (Unpaid = 1, Paid = 2).

### P-06 English name of exactly 255 characters is accepted
- **Priority:** Medium
- **Steps:**
  1. Send a create request with an English name of 255 characters.
- **Expected result:** the project is saved.
- **Automation:** Automate (API). Boundary value, pairs with P-15.
- **Source:** `ProjectRequest`: `max:255`.

### P-07 One guard is accepted
- **Priority:** Medium
- **Steps:**
  1. Send a create request with 1 guard.
- **Expected result:** the project is saved.
- **Automation:** Automate (API). Boundary value, pairs with P-20.
- **Source:** `ProjectRequest`: `min:1`.

### P-08 Assign a free PMO
- **Priority:** Medium
- **Preconditions:** the test PMO, not assigned to any project on the chosen dates.
- **Steps:**
  1. Create a project and choose that PMO.
- **Expected result:** the PMO is assigned and appears in the PMO history.
- **Automation:** Manual. Question 4: assigning sends a real push notification.
- **Source:** `Admin/ProjectController::store()`: PMO assignment and `ProjectPmoHistory`.

### P-09 Assign a PMO busy on dates that do not overlap
- **Priority:** Low
- **Preconditions:** the test PMO assigned to another project.
- **Steps:**
  1. Create a project for the same PMO, starting after the other project ends.
- **Expected result:** the PMO is assigned.
- **Automation:** Manual. Question 4.
- **Source:** `Admin/ProjectController::store()`: `getBusyPmoIds()`. The overlap logic itself was not read.

### P-10 Delete a project with no contracts
- **Priority:** High
- **Steps:**
  1. Create a project.
  2. Delete it (`DELETE /provider/projects/{id}`).
- **Expected result:** the message `deleted successfully`, and the project leaves the list.
- **Automation:** Automate (API). It is also the cleanup used by every other test, so it is written first.
- **Automated by:** —
- **Source:** `Admin/ProjectController::destroy()`.

### P-11 Archive and restore an ended project
- **Priority:** Low
- **Preconditions:** an existing project whose end date has passed. The create form cannot make one.
- **Steps:**
  1. Archive the project.
  2. Restore it.
- **Expected result:** archived with `Project archived successfully`, then restored with `Project restored successfully`.
- **Automation:** Manual. Question 4: the data cannot be created cheaply.
- **Source:** `Admin/ProjectController::archive()` and `restoreArchive()`.

---

## Invalid cases

### P-12 Empty form shows an error under each required field
- **Priority:** Medium
- **Steps:**
  1. Open the create project page.
  2. Save without filling anything.
- **Expected result:** nothing is saved, and an error appears under each name, each description, the client, both dates and the guard count.
- **Automation:** Automate (UI). It checks that the user sees the errors, which the API cannot show.
- **Source:** `ProjectRequest::rules()`.

### P-13 Duplicate Arabic name
- **Priority:** High
- **Preconditions:** a project created in the same case.
- **Steps:**
  1. Send a create request with the Arabic name of that project and a new English name.
- **Expected result:** rejected with an error on `name_ar`.
- **Automation:** Automate (API).
- **Source:** `ProjectRequest`: `Rule::unique('projects')`.

### P-14 Duplicate English name
- **Priority:** High
- **Steps:** as P-13, duplicating the English name.
- **Expected result:** rejected with an error on `name_en`.
- **Automation:** Automate (API).
- **Source:** `ProjectRequest`: `Rule::unique('projects')`.

### P-15 English name of 256 characters
- **Priority:** Medium
- **Steps:**
  1. Send a create request with an English name of 256 characters.
- **Expected result:** rejected with `English project name must not exceed 255 characters.`
- **Automation:** Automate (API). Boundary value, pairs with P-06.
- **Source:** `ProjectRequest`: `max:255` and `messages()`.

### P-16 Arabic description of 256 characters
- **Priority:** Medium
- **Steps:**
  1. Send a create request with an Arabic description of 256 characters.
- **Expected result:** rejected with `Arabic project description must not exceed 255 characters.`
- **Automation:** Automate (API).
- **Source:** `ProjectRequest`: `max:255` and `messages()`.

### P-17 Start date in the past
- **Priority:** High
- **Steps:**
  1. Send a create request with yesterday as the start date.
- **Expected result:** rejected with an error on `start_date`.
- **Automation:** Automate (API). The screen's date picker blocks past dates (`min` set to today), so the server rule can only be reached through the API. Check the picker once by hand.
- **Source:** `ProjectRequest`: `after_or_equal:today` on POST.

### P-18 End date equal to start date
- **Priority:** High
- **Steps:**
  1. Send a create request with the same date for start and end.
- **Expected result:** rejected with an error on `end_date`.
- **Automation:** Automate (API).
- **Source:** `ProjectRequest`: `after:start_date`.

### P-19 End date before start date
- **Priority:** High
- **Steps:**
  1. Send a create request with start date in one week and end date tomorrow.
- **Expected result:** rejected with an error on `end_date`.
- **Automation:** Automate (API).
- **Source:** `ProjectRequest`: `after:start_date`.

### P-20 Zero guards
- **Priority:** Medium
- **Steps:**
  1. Send a create request with 0 guards.
- **Expected result:** rejected with an error on `guards`.
- **Automation:** Automate (API). Boundary value, pairs with P-07.
- **Source:** `ProjectRequest`: `min:1`.

### P-21 Guard count with a fraction
- **Priority:** Medium
- **Steps:**
  1. Send a create request with 1.5 guards.
- **Expected result:** not agreed. The rule checks `numeric`, not `integer`, so the value is probably accepted.
- **Automation:** Waiting (question 2). Run by hand, report to the vendor, automate after the decision.
- **Source:** `ProjectRequest`: `numeric`.

### P-22 Another provider's id in the request
- **Priority:** High
- **Steps:**
  1. Send a create request that includes the `provider_id` of a different provider.
- **Expected result:** the project is saved under the employee's own provider, not the one sent.
- **Automation:** Automate (API). The request has to be changed by hand, which the screen does not allow.
- **Source:** `ProjectRequest::rules()`: `request->add(['provider_id' => ...])` for employees.

### P-23 Client of another provider
- **Priority:** High
- **Steps:**
  1. Send a create request with the `client_id` of a client that belongs to another provider.
- **Expected result:** not agreed. Business expects a rejection, but the rule only checks that the client exists.
- **Automation:** Waiting (question 2).
- **Source:** `ProjectRequest`: `exists:clients,id`.

### P-24 Employee without `add_projects`
- **Priority:** High
- **Preconditions:** an employee account without `add_projects`.
- **Steps:**
  1. Open the create project page with that account.
- **Expected result:** access is refused.
- **Automation:** Waiting (question 4): no such account on the demo yet.
- **Source:** `Admin/ProjectController::create()` and `store()`: `authorize('add_projects')`.

### P-25 PMO busy on overlapping dates
- **Priority:** Medium
- **Preconditions:** the test PMO assigned to a project on overlapping dates.
- **Steps:**
  1. Create a project with that PMO.
- **Expected result:** the message `This PMO is already assigned to another project with overlapping dates`. The project itself is still saved, without a PMO; delete it afterwards.
- **Automation:** Manual. Question 4: real push notifications.
- **Source:** `Admin/ProjectController::store()`: `getBusyPmoIds()`.

### P-26 Delete a project with an active contract
- **Priority:** High
- **Preconditions:** an active project with a contract whose dates include today.
- **Steps:**
  1. Delete the project.
- **Expected result:** not deleted, with the message `Cannot delete project with active contracts`.
- **Automation:** Waiting (question 4): needs the contract API, built with the contract module.
- **Source:** `Project::hasActiveContracts()` (checks contract dates only).

### P-27 Delete the same project twice
- **Priority:** Medium
- **Steps:**
  1. Delete a project.
  2. Send the delete request again for the same project.
- **Expected result:** not agreed. The current behavior restores the project with `Restored successfully`.
- **Automation:** Waiting (question 2): confirm with the vendor that this is intended.
- **Source:** `Admin/ProjectController::destroy()` (`restore()` when `deleted_at` is set).

### P-28 Archive a project that has not ended
- **Priority:** Low
- **Steps:**
  1. Create a project.
  2. Archive it.
- **Expected result:** not archived, with the message `Only completed projects can be archived`.
- **Automation:** Automate (API).
- **Source:** `Project::canBeArchivedManually()`.

---

## Open questions

- [ ] Is there a demo employee account without `add_projects` (P-24)?
- [ ] Is there an ended project on the demo for P-11?
- [ ] Vendor: is restoring on a second delete intended (P-27)? Should a fractional guard count be rejected (P-21)? Should a client from another provider be rejected (P-23)?
- [ ] The employee login form fields (`POST /provider/login`) are not read yet.
