# HR Employee Onboarding Workflow

Workflow templates that open an onboarding run for a new hire and mark onboarding check-ins as due each day.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)

## 1. Quick start

The package holds workflow templates only. It declares no function and no route, so there is no code example: you activate a template.

1. Install the extension in your project.
2. Open the **New-hire onboarding** draft or the **Check-ins due** draft.
3. Activate the workflow.
4. For a new hire, start **New-hire onboarding** with the hire's id, name, email, role template and start date. **Check-ins due** runs on its schedule.

## 2. What it does and does not do

**New-hire onboarding** (`hr_new_hire_onboarding`)

- Trigger: manual. An operator starts it with the hire's id, name, email, role template and start date.
- Step 1: inserts a row into the `hr_onboarding_runs` collection with those fields and the status `started`.

**Check-ins due** (`hr_checkins_due`)

- Trigger: scheduled, daily at 09:00. A missed run is run once.
- Step 1: updates rows in the `hr_onboarding_checkins` collection whose status is `scheduled` and whose `due_on` date has arrived, setting the status to `due`. The 30, 60 and 90-day offsets are held in the check-in rows, not in the schedule.

**Not included.** Form and tax collection, identity verification, background check, equipment ordering, account provisioning, first-week scheduling, training enrolment, the day-1 welcome, check-in scheduling, and sending the check-in survey are not part of the templates. Add them on the workflow canvas.

## 3. Requirements

- A project with the extension installed.
- The project collections the templates write to: `hr_onboarding_runs`, `hr_onboarding_checkins`.
- No credential, no external account and no permission.

## 4. Install and configure

Install the extension in your project. It declares no permission and has no setting.

| Feature flag | Scope | Default | Description |
|---|---|---|---|
| `enable_background_check` | project | on | Run the background-check step via the configured integration extension. |
| `enable_equipment_provisioning` | project | on | Chain the Procurement Approval Workflow for equipment ordering. |

No template step reads a feature flag.

## 5. Troubleshooting

| You see | Cause | Fix |
|---|---|---|
| A check-in stays `scheduled` | Its `due_on` date has not arrived, or the **Check-ins due** workflow is not active. | Check the row's `due_on` and activate the workflow. |
| A hire receives no check-in survey | Sending the survey is not part of the templates. | Add it on the workflow canvas. |
| A step you expect does not run | The step is not part of the template (section 2). | Add it on the workflow canvas. |

## 6. What it stores and where it sends data

The package declares no tables, functions or permissions of its own. The `hr_onboarding_runs` rows hold the hire's name and email, so treat that collection as personal data in your project. The check-in template updates `hr_onboarding_checkins`. The templates call no vendor host.

## 7. Limits

The package declares no rate limit, payload cap or quota.

## 8. Placeholders

| Placeholder | Meaning |
|---|---|
| none | This page uses no placeholder. |
