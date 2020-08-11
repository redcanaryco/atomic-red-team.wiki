# Things to Consider before Execute an Atomic Test
* Get Permission
* Use a test lab (download windows VM, Detection Lab or Splunk Attack Range)
* Use a reperesentative test system
* Consider disabling blocking controls

# Execute an Atomic Test Manually

![image](https://user-images.githubusercontent.com/22311332/89957415-92d29980-dbf4-11ea-888d-dfa5fce7cfc3.png)

What does your security solution observe?
- You may see a file modification in the user’s profile.
- You may detect network connections made by regsvr32.exe to an external IP.
- There may be an entry in the proxy logs.
- You may observe the scrobj.dll loading on Windows.
- Or you might not observe any behavior on the endpoint or network.

This is why we test! We want to identify visibility gaps and determine where we need to make improvements.

# Execute an Atomic Test with and Execution Framework

There are a variety of [Execution Frameworks](https://github.com/redcanaryco/atomic-red-team/tree/master/execution-frameworks) that automate the execution of the atomic tests defined in this repository. The most actively maintained and feature rich execution framework is the PowerShell [Invoke-AtomicRedTeam](https://github.com/redcanaryco/invoke-atomicredteam) framework. It works cross-platform for executing atomic tests locally or on remote machines. 
