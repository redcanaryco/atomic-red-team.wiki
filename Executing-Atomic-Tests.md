# Things to Consider before Execute an Atomic Test
* Get Permission
* Use a test lab (download windows VM, Detection Lab or Splunk Attack Range)
* Use a reperesentative test system
* Consider disabling blocking controls

# Execute an Atomic Test Manually

# Execute an Atomic Test with and Execution Framework

There are a variety of [Execution Frameworks](https://github.com/redcanaryco/atomic-red-team/tree/master/execution-frameworks) that automate the execution of the atomic tests defined in this repository. The most actively maintained and feature rich execution framework is the PowerShell [Invoke-AtomicRedTeam](https://github.com/redcanaryco/invoke-atomicredteam) framework. It works cross-platform for executing atomic tests locally or on remote machines. 
