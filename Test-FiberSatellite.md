## SYNOPSIS
"Pings" a group of sites or servers and gives a response in laymans terms.

## DESCRIPTION 
"Pings" a group of sites or servers and gives a response in laymans terms. 
This started due to our need to find out if transport was over fiber or bird.  
There are some default remote sites that it will test, but you can pass your own if you only want to check one or two sites. 

### PARAMETER
1. Sites - A single or list of sites or servers that you want to test against.
1. Simple - Provides a single output line for those who just need answers.
1. Log - Sends the output to a log file.
1. ReportFolder - The folder where the output log will be sent.

### EXAMPLES
Test-FiberSatellite -Sites Value
    
Test-FiberSatellite -Simple
Creates a simple output

Test-FiberSatellite -Log -ReportFolder Value
Sends the log to the folder identified.

### LINK
Get-Help -Online Test-FiberSatellite
https://github.com/KnarrStudio/ITPS-Tools/wiki

### OUTPUT
CSV
