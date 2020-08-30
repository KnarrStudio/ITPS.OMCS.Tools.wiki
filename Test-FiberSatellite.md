## SYNOPSIS
"Pings" a group of sites or servers and gives a response in layman's terms.

## DESCRIPTION 
"Pings" a group of sites or servers and gives a response in layman's terms. 
This started due to our need to find out if transport was over fiber or bird.   
There are some default remote sites that it will test, but you can pass your own if you only want to check one or two sites.  

### PARAMETER 
1. Sites - A single or list of sites or servers that you want to test against. 
1. Simple - Provides a single output line for those who just need answers. 
1. Log - This switch allows you to identify a log "text" file and/or a CSV file to send the information to.  


### EXAMPLES 
Test-FiberSatellite -Sites Value 
The default values are: ('localhost', 'www.google.com', 'www.bing.com', 'www.wolframalpha.com', 'www.yahoo.com') 
    
Test-FiberSatellite -Simple 
Creates a simple output using the default site list 

Test-FiberSatellite -Log -ReportFile Value 
Creates a log file with the year and month to create a monthly log. 

Test-FiberSatellite -Log -ReportCsv Value 
If the file exist is will add the results to that file for trending.  If it doesn't exist, it will create it. 

### LINK
Get-Help -Online Test-FiberSatellite 
https://github.com/KnarrStudio/ITPS-Tools/wiki 

### OUTPUT 
.CSV 
.Log 
