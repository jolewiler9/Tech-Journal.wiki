# Week 5 - Creating a Linked Clone in vCenter using PowerCLI
## Overview
This week’s lab focused on extending our existing PowerShell module (480-utils.psm1) to automate the creation of linked clones in a vCenter/ESXi environment. The objective was to build upon previous milestones by writing a function that allows users to interactively select a VM and create a linked clone from its "Base" snapshot.

## Objectives
* Implement PowerCLI automation for VM cloning.
* Ensure user interaction via Read-Host and selection functions.
* Validate user inputs and provide graceful error handling.
* Store and retrieve configuration details from 480.json.
* Successfully create a linked clone from a VM snapshot.

## Steps Taken
1. Setting Up the Script Structure
The lab built on an existing script structure:

`480driver.ps1`: The main script that the user runs.
`480-utils.psm1`: The module where new functions are added.
`480.json`: Stores vCenter configuration details.

2. Implementing the New-LinkedClone Function
A new function New-LinkedClone was added to 480-utils.psm1. It:

* Prompts users for VM name, clone name, ESXi host, and datastore.
* Validates that the source VM exists.
* Ensures a snapshot named "Base" is available.
* Uses New-VM -LinkedClone to create the new VM.

```powershell
Function New-LinkedClone {
    param (
        [string]$sourceVM,
        [string]$cloneName,
        [string]$esxiHost,
        [string]$datastore
    )

    try {
        $vm = Get-VM -Name $sourceVM -ErrorAction Stop
        if (-not $vm) { throw "VM '$sourceVM' does not exist." }

        $snapshot = Get-Snapshot -VM $vm | Where-Object { $_.Name -eq "Base" }
        if (-not $snapshot) { throw "No 'Base' snapshot found for VM '$sourceVM'." }

        $host = Get-VMHost -Name $esxiHost -ErrorAction Stop
        $ds = Get-Datastore -Name $datastore -ErrorAction Stop

        Write-Host "Creating Linked Clone '$cloneName' from '$sourceVM'..."
        New-VM -Name $cloneName -VM $vm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $host -Datastore $ds

        Write-Host "Linked Clone '$cloneName' created successfully!" -ForegroundColor Green
    }
    catch {
        Write-Host "Error: $_" -ForegroundColor Red
    }
}