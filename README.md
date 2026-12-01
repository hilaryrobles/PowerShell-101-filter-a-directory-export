# 🔐 PowerShell 101: Filter a Directory Export

A beginner-friendly PowerShell project demonstrating how to import, filter, and export directory data to generate a report of enabled IT department accounts.

## 📌 Overview

This project focuses on using PowerShell to simplify a common IT administration task: retrieving specific user information from a directory export.

For this exercise, I worked with a sample directory export in CSV format and was given a request from the Director of IT at Larkspur Logistics (a fictional company). The goal was to generate a list of employees in the IT department whose accounts were enabled, including their display name, sign-in name, and job title.

Rather than manually reviewing the CSV file, I used PowerShell to import the data, filter the accounts based on specific criteria, select the required attributes, and export the results into a new CSV file.

## 🎯 Project Objectives

- Import directory data from a CSV file using `Import-Csv`.
- Understand how PowerShell converts CSV rows into objects.
- Filter user accounts by department and account status using `Where-Object`.
- Select specific user attributes using `Select-Object`.
- Export the filtered results into a new CSV file using `Export-Csv`.
- Understand how the PowerShell pipeline connects multiple commands.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| PowerShell | Importing, filtering, and exporting directory data |
| CSV | Storing sample directory information and report output |
| Visual Studio Code | Writing and executing PowerShell scripts |

## 📋 Scenario

**Request from:** Daniel Reyes, Director of IT, Larkspur Logistics

**Objective:** Generate a report of all employees in the IT department whose accounts are enabled.

The report must include the following information:

- Display Name
- User Principal Name (sign-in name)
- Job Title

The provided directory export contains user information such as names, departments, job titles, and account status.

## ⚙️ Implementation

The script uses four PowerShell cmdlets connected through the pipeline to process the directory data.

| Cmdlet | Purpose |
|--------|---------|
| `Import-Csv` | Imports the directory export into PowerShell as objects |
| `Where-Object` | Filters users based on department and account status |
| `Select-Object` | Selects the required user attributes |
| `Export-Csv` | Exports the filtered results into a new CSV file |

### PowerShell Script

```powershell
# Import the directory.csv file.
Import-Csv ./directory.csv |

# Keep only enabled accounts in the IT department.
Where-Object { $_.Department -eq 'IT' -and $_.AccountEnabled -eq 'True' } |

# Select the columns we want to include in the output.
Select-Object DisplayName, UserPrincipalName, JobTitle |

# Export the results to a new CSV file.
Export-Csv ./it-staff.csv -NoTypeInformation
```

### How It Works

1. **Import the data:** `Import-Csv` reads the directory export and converts each row into a PowerShell object. The CSV headers become object properties that can be accessed and used in subsequent commands.

2. **Filter the accounts:** `Where-Object` keeps only users whose `Department` property equals `IT` and whose `AccountEnabled` property equals `True`.

3. **Select the attributes:** `Select-Object` keeps only the `DisplayName`, `UserPrincipalName`, and `JobTitle` properties requested in the original ticket.

4. **Export the results:** `Export-Csv` saves the filtered objects into a new file named `it-staff.csv`. The `-NoTypeInformation` parameter prevents an additional type information header from being included in the output.

The pipeline (`|`) passes the output of each command directly into the next, allowing the entire process to run as one sequence.

## 📊 Results

After running the script, PowerShell generated a new CSV file named `it-staff.csv`.

I opened the exported file in Excel to verify that the results matched the original request. The report contained only enabled accounts belonging to the IT department, along with the three requested attributes:

- Display Name
- User Principal Name
- Job Title

This confirmed that the script successfully filtered the directory data and generated the requested report.

## 💡 Key Takeaways

This exercise helped reinforce how PowerShell can be used to work with structured data and automate everyday administrative tasks.

Some of the concepts I gained more experience with include:

- Working with imported CSV data and PowerShell objects.
- Accessing object properties to retrieve specific user information.
- Using comparison operators and multiple conditions to filter data.
- Combining cmdlets through the pipeline.
- Exporting selected information into a separate report.

Most importantly, I became more comfortable understanding how individual PowerShell commands work together to accomplish a task. What initially seemed like several separate steps became a straightforward process once I understood how the pipeline connects them.

## 📝 Walkthrough

For a more detailed explanation of the exercise, including my approach, command breakdowns, and screenshots of the results, check out the accompanying blog post:

[PowerShell 101: Filter a Directory Export](https://www.hilaryrobles.com/blog/powershell-101-filter-a-directory-export)

## 📚 References & Resources

- [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Import-Csv](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/import-csv)
- [Where-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/where-object)
- [Select-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-object)
- [Export-Csv](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/export-csv)

---

*This project was completed as part of my ongoing PowerShell learning journey.*
