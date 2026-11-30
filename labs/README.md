# Practice lab plan

**Status: Planned.** These exercises are ready to carry out. Completed results and screenshots have not yet been added.

Use a personal Windows computer or an authorized lab. These exercises do not require a paid cloud account. Use the [lab report template](../templates/lab-report.md) to save your own observations.

## Lab 1: map a working connection

**Question:** What lets this device reach a website?

1. Draw your actual connection: device, Wi-Fi access point or router, and upstream connection. Label what you know and what you cannot see.
2. Run `ipconfig /all` and identify the active adapter, IP address, default gateway, DNS servers, and DHCP setting.
3. Run `nslookup example.com` and record the actual response.
4. In Windows PowerShell, run `Test-NetConnection -ComputerName example.com -Port 443`.
5. Explain the difference between resolving a hostname and reaching its service port.

**Evidence to save:** A redacted configuration summary, actual command results, a simple diagram, and a short explanation.

## Lab 2: investigate a browser application

**Question:** Where does the Data Management project save its records?

1. Open the [Data Management project](https://github.com/Binusss/DataManagement) using the setup instructions in its README.
2. Select **Specialization Type** and add two fictional names, such as `Demo General` and `Demo Dental`.
3. Refresh the page in the same browser and check whether the rows remain.
4. Export the selected table as CSV and inspect the header and rows in a text editor.
5. Export a backup before importing: the current import function replaces the selected table.
6. Compare the page in a separate browser profile and explain the role of browser storage.

**Evidence to save:** Screenshots containing only fictional data, the observed CSV header, and a short explanation of browser storage versus a server database.

## Lab 3: collect evidence for a slow application

**Question:** What observations would help another technician investigate?

1. Choose a normal application on your own device; do not deliberately overload the system.
2. Open Task Manager and observe CPU, memory, and disk activity before and during a normal task.
3. Note the application version, available storage, and what happened during the task.
4. Complete a practice [support ticket](../templates/support-ticket.md). If no fault occurs, record a baseline observation rather than inventing a failure.

**Evidence to save:** Redacted observations and a completed practice ticket, including what the evidence does and does not establish.

## Completion checklist

For each lab, include the date and environment, commands or steps actually used, actual results, your interpretation, and remaining questions. Mark it completed only after you have carried it out. Keep planned work and simulated examples labeled.

Before publishing screenshots, remove names, account details, hostnames, MAC addresses, internal domains, and other private information. Avoid capturing passwords, tokens, or other people's information.
