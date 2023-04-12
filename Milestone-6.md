# Creating Virtual Switch
* Parameters: VM Host
* This is a beefy bit of code, but it contains a number of features that are included simply to enhance the user experience.
```
function vSwitch([string] $vmHost)
# Creates a virtual switch in vCenter
{
    # prompts user
    $uInput = Read-Host "Would you like to create a new virtual switch? (y/n)"

    if ($uInput -eq "y" -or $uInput -eq "Y")
    {
        $switchName = Read-Host "Please enter the name of the new virtual switch"
        # Creates new switch
        $vswitch =  New-VirtualSwitch -VMHost $vmHost -Name $switchName
        
        # Prompts user
        $portPrompt = Read-Host "Create and assign port group? (y/n)"

        if ($portPrompt -eq "y" -or $portPrompt -eq "Y")
        {
            # calls protgroup function
            portGroup -vmHost $vmHost -vswitch $vswitch
        }
        elseif ($portPrompt -eq "n" -or $portPrompt -eq "N") 
        {
            # see ya
            Write-Host "goodbye"
            exit
        }
        else
        {
            # error message on invalid input
            Write-Host "No valid input detected" -ForegroundColor Yellow
        }
        }
        return $vswitch

    elseif ($uInput -eq "n" -or $uInput -eq "N") 
    {
        # see ya
        Write-Host "goodbye"
        exit
    }
    else
    {
        # error message on invalid input
        Write-Host "No valid input detected" -ForegroundColor Yellow
        vSwitch
    }
}
```
* Note that this function calls upon another function called "portGroup". This is an optional feature for this function, and can be isolated as an independent menu option.

# Creating a Port Group
* Parameters: VM Host, Virtual Switch
```
function portGroup([string] $vmHost, $vswitch)
# Creates a portgroup in vcenter and assigns it to a virtual switch
{
    # Gathering input
    $namePrompt = Read-Host "Enter the name of the new port group"
    $vlanPrompt = Read-Host "Enter the VLAN ID"

    # Assigns port
    Get-VMHost -name $vmHost | Get-VirtualSwitch -name $vSwitch.Name | New-VirtualPortGroup -name $namePrompt -VLanId $vlanPrompt

}
```
* This function is called upon by the vSwitch function in my code, but it can be isolated to work independently.

# Get VM Name, IP, and MAC
* Parameters: VM Name
```
function vmDetails([string] $vmName)
# Gets the details of a chosen VM
{
    # Gathering details
    $ip = (Get-VM -Name $vmName).Guest.IPAddress
    $mac = Get-VM -Name $vmName | Get-NetworkAdapter | Select-Object -ExpandProperty MacAddress

    # Prints Details
    Write-Host "VM Name: $vmName"
    Write-Host "VM IP Address: " $ip[0]
    Write-Host "VM MAC Address: " $mac[0]
}
```