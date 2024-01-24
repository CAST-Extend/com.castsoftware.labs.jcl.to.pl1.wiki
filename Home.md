Welcome to the com.castsoftware.labs.jcl.to.pl1 wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

<a name="introduction"></a>
# Introduction 
This extension provide sample configuration for JCL to PL1 link creation.

<a name="situation"></a>
# In what situation should you install this extension?
When your Mainframe application contains PL/1 batch programs, and JCL jobs source code is delivered.    
The following pattern is supported:    
- Pattern for Specific launcher - EXEC IPC1DBMP,NAME=**PLIPGM1**,PSB=PLIPGM1, where PLIPGM1 parameter value is the PL/1 program name.


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.2.11 and 8.3.4, and will be also in future versions.
It relies on AdvancedJCL.xml parametrization and Extension SDK.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

However, the AdvancedJCL.xml config must be copied. 
This configuration is not plug-and-play.
2 files are delivered in folder **JCL config to be copied to AIP root folder**.
Depending on your previous configuration:
* Merge manually : Edit your AdvancedJCL.xml, and copy content of snippet (**recommended**).
* Replace full file. Please note the provided file comes for AIP 8.3.3 (same as 8.1, 8.2,..).


<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
none.        
Perform a normal Mainframe Analyzers analysis for the JCL part.
Perform a normal PL/1 analysis (Product extension) for the PL/1 part.

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
At End of analysis (Mainframe analyzer and PL1 Universal Analyzer) + any other analysis unit, the Extension point End Application is launched.
There the com.castsoftware.labs.jcl.to.pl1 extension will link COBOL prototypes and PL1 MainProcedure objects of same name.

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:
Mainframe analyzer log : responsible to create the Cobol program prototype    
Application Extension log : run the Update CAST KB wrapper to create the links.     
     this log is stored in LISA folder.


<a name="expect"></a>
# What results can you expect?


## List of custom objects
| ID       | type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
|7002000|PLIUnknownProcedure|Call Statement - Create object if object does not exists in KB. |


New links will be created.


<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| matchlink        | COBOL Program  |  PLIMainProcedure |  Match link (X) is used since caller and callee are the same object                                           |matchlink | PLIUnknownProcedure | Cobol/Assembler Program ||
|matchlink | CAST_COBOL_ProgramPrototype | PLIMainProcedure ||
|includeLink| PLI/PLC procedure | PLC procedure(parent object)|EXEC SQL INCLUDE|
|callLink| PLI/PLC procedure | PLIUnknownProcedure||
|matchlink| PLCInclude | 'Table','View','Missing Table','Synonym'||
|uselink|Parent object|'PLI DB2 Table' ,'PLC DB2 Table'||


<a name="graphical"></a>
## Sample graphical view in Enlighten

![Sample view of JCL to PL/1 links](https://github.com/CAST-Extend/com.castsoftware.labs.jcl.to.pl1/blob/master/jcl2pl1link_gv.png?raw=true)

<a name="rules"></a>
## List of quality rules
none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- Pattern for EXEC PGM=PLIPROGNAM  is not managed
- Pattern for PLIPROGNAM is SYSIN area  is not managed

<a name="RN"></a>
# Release Notes

## Version 2.1.0 Release Notes
* Initial version, using Update CAST KB wrapper.
* User reported no link created

## Version 2.1.1 Release Notes
* Change in design, replaced Update CAST KB wrapper by SDK ORM APIs : application.objects().has_type(atype)
* test successful

## Version 2.1.2 Release Notes
* creates unknown pli procedure
* matchlink is created between unknown pli procedure and cobol/asm programs.
* matchlink is created between pli object and unknown cobol object for microfocus PLILINK ctl file
* include link is created between PLI/PLC procedure to PLC procedure
* call link is created between PLI/PLC procedure to unknwon pli procedure
* matchlink is created between PLI/PLC table object to Database objects
* uselink is created between parent object and PLI/PLC DB2 Table object