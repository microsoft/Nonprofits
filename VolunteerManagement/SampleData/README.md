# Volunteer Management sample data

This folder has sample data for Volunteer Management. Use it to try the app, run a demo, or train
people. The data is a Configuration Migration Tool export, in English and in French.

> [!IMPORTANT]
> This is demo data only. Don't import it into a production environment. All people, emails,
> addresses, and phone numbers are made up.

## What's included

| File | Description |
|---|---|
| `data_schema.xml` | The tables and columns in the sample data. |
| `1033/data.xml` | The records in English (language code 1033). |
| `1036/data.xml` | The same records in French (language code 1036). |
| `[Content_Types].xml` | A file the Configuration Migration Tool needs inside the zip file. |

Both languages use the same record IDs. Import only one language into an environment.

The data has 105 records:

| Table | Records |
|---|---|
| Contact (`contact`) | 14 |
| Engagement Opportunity (`msnfp_engagementopportunity`) | 4 |
| Engagement Opportunity Schedule (`msnfp_engagementopportunityschedule`) | 10 |
| Engagement Opportunity Participant Qualification (`msnfp_engagementopportunityparticipantqual`) | 2 |
| Engagement Opportunity Preference (`msnfp_engagementopportunitypreference`) | 2 |
| Engagement Opportunity Setting (`msnfp_engagementopportunitysetting`) | 5 |
| Group (`msnfp_group`) | 3 |
| Group Membership (`msnfp_groupmembership`) | 16 |
| Message (`msnfp_message`) | 4 |
| Participation (`msnfp_participation`) | 20 |
| Participation Schedule (`msnfp_participationschedule`) | 15 |
| Preference Type (`msnfp_preferencetype`) | 3 |
| Qualification Type (`msnfp_qualificationtype`) | 7 |

The schema also lists the Availability, Preference, and Public Engagement Opportunity tables, but
the sample data has no records for them.

The records don't include an owner or a "created by" user. When you import them, the user who runs
the import becomes the owner. The messages don't include a sender.

None of the engagement opportunities are imported as closed, and all of them use shifts. If you want
a closed engagement opportunity for your demo, close Hawthorne Garden Day in the app after the import.

### What happens during the import

The import runs the normal Volunteer Management plug-ins, the same as when a user creates the records
in the app. As a result, the import also creates some records that aren't in the sample data:

- A "Thank you for Signing Up" message and an email activity for each of the 5 volunteers who signed
  up for Environment Education Day Instructors. The emails go to made-up contoso.com addresses. By
  default the emails are only marked as sent, not actually sent. They're sent only if the
  Enable Volunteer Email (`msnfp_EnableVolunteerEmailing`) environment variable is set to `yes`.
- Public engagement opportunity records for the engagement opportunities that are published to the web.
- Updated counts on engagement opportunities, shifts, and contacts, such as the number of participants.

## Prerequisites

1. A Microsoft Dataverse environment that isn't used for production.
1. Common Data Model for Nonprofits, installed first. See
   [Common Data Model for Nonprofits](../../CommonDataModelforNonprofits/README.md).
1. Volunteer Management, installed after Common Data Model for Nonprofits. See
   [Deploy Volunteer Management](../../Documents/dataverse-build-and-deploy.md).
1. A user with the System Administrator or System Customizer security role in the environment.

## Import the sample data

### Step 1: Create the zip file

The zip file must have these three files at its top level, not in a subfolder:

- `data_schema.xml`
- `data.xml` from the language folder you want (`1033` for English or `1036` for French)
- `[Content_Types].xml`

For example, in PowerShell, from this folder:

```powershell
$language = "1033"   # Use "1036" for French
$staging = Join-Path $env:TEMP "VolunteerManagementSampleData"
New-Item -ItemType Directory -Path $staging -Force | Out-Null
Copy-Item -LiteralPath "data_schema.xml", "[Content_Types].xml" -Destination $staging
Copy-Item -LiteralPath "$language\data.xml" -Destination $staging
Compress-Archive -Path "$staging\*" -DestinationPath ".\SampleData_$language.zip" -Force
```

### Step 2: Import the zip file

Use one of these options.

#### Option A: Power Platform command-line interface (CLI)

The `pac data` commands work only in the Windows (.NET Framework) version of the Power Platform
command-line interface (CLI). See
[Install the Power Platform CLI](https://learn.microsoft.com/power-platform/developer/cli/introduction).

```powershell
pac auth create --environment https://yourorg.crm.dynamics.com
pac data import --data .\SampleData_1033.zip
```

For more options, see
[pac data import](https://learn.microsoft.com/power-platform/developer/cli/reference/data#pac-data-import).

#### Option B: Configuration Migration Tool

1. Open the Configuration Migration Tool. To get it, run `pac tool cmt`, or see
   [Download tools from NuGet](https://learn.microsoft.com/power-platform/alm/download-tools-nuget).
1. Select **Import data**, and then sign in to your environment.
1. Select the zip file you created, and then select **Import Data**.

For more information, see
[Import configuration data](https://learn.microsoft.com/power-platform/admin/manage-configuration-data#import-configuration-data).
