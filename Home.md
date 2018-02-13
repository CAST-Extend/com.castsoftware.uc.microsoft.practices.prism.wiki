Welcome to the com.castsoftware.uc.microsoft.practices.prism wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
This extension adds support for **Microsoft Practices Prism Library**.
It manages the following aspects:
* Create links for :
  - Mvvm Commanding (DelegateCommand)
  

# In what situation should you install this extension?
When your .NET application uses **Microsoft Practices Prism Library**, with usage of Mvvm's DelegateCommand.
See [Creating a Delegate Command](https://msdn.microsoft.com/en-us/library/ff921122(v=pandp.40).aspx)

## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)| 

# Microsoft Practices Prism Library versions compatibility

This extension is compatible with following versions of Microsoft Practices Prism Library:

| Microsoft Practices Prism Library version   | Supported | Comment |
| -----------------------------|:---------:|:--------|
| Prism 5.0                    |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  | not tested  |
| Prism 4.1                    |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  | used for the development  |
| Prism 4.0                    |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   |
| Prism 2.x                    |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |  not tested |

# CAST AIP compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.2.8, 8.3.1 and will be also in future versions.
It relies on Extension SDK API, and comes with its own AIP upgrade (backward compatible)

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)    | 

# Configuration instructions

Once registered (Manage Extension with Server Manager), this extension is integrated to the normal process of a .Net analysis.




# Operation instructions

## Source preparation and analysis configuration instructions
none.       
the extension will work at application level (after all analyzers)


## Analysis processing

Analysis will be conducted as follow:                
* The application level part will run on the selected source code, and it will process the .cs file(s).
  * This task writes in the log file "ApplicationExtensions.castlog" from LISA folder. This log is important to check.   
     

## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Errors should be fixed.
  * Warning messages should be explained or fixed        
Following Warning message is harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	<a message ...>         

* Check Analysis Unit content
  * nothing to do, as no object are created.
    

# What results can you expect?

## List of custom objects
none



## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| calllink        | C# Method       |  C# Method      |  <explain the criteria for link creation >                      |

## Sample graphical view in Enlighten

<Insert here a representative GV depicting the links between C# methods>


## List of quality rules 

none


# Known issues

- none reported


# Limitations and potential enhancements

- enhance the log to report number of parsed files, nb of links created
- manage other parts of the Prism library : CompositeCommand (if needed), Prism.Wpf, Prism.Unity, Prism.Autofac, ...



# Versions

## Version 1.0.0 Release Notes
*  First version written as part of application onboarding, with specific customer extension id. Not packaged.

## Version 1.1.0 Release Notes
* Update to 1.5.16.
* New extension id.
* Documentation on GitHub.
* First published

