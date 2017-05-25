## Introduction

AF.Transaction is a Transaction manager component. This component make it easy to manage transaction even for cross databases.

This component can be used for Dotnet assemblies and WCF services. 
How to get

This is nuget package. It can be installed through nuget package manager.

## Step by Step implementation guide of AF.Transaction

Open Visual studio and add below projects

1) Asp.Net web application
2) WCF service
3) Class library for Business layer
4) Class library for Common functionalities
5) Class library for Data access layer
6) Class library for DTO classes

This component can be used both for normal classes and WCF services. We will create two different pages to demonstrate both implementations.

For other Dot net technologies, we can use this component. However we need to write code to manage the Transaction.

### Transaction with normal classes

Create web form name **TransactionDemo.aspx** in web project. we will use three layer for this implementation.

Create below class & interfaces

1) ITransactionDemoBL in business layer project **AF.Transaction.Business**
2) TransactionDemoBL in business layer project **AF.Transaction.Business**
3) BLFactory in business layer project **AF.Transaction.Business**
4) ITransactionDemoDAL in data access layer project **AF.Transaction.Data**
5) TransactionDemoDAL in data access layer project **AF.Transaction.Data**
6) DataFactory in data access layer project **AF.Transaction.Data**
7) TransactionEntity in DTO project **AF.Transaction.Entity**
8) Result in common project **AF.Transaction.Common**

Complete CRUD operation for this implementation. I am not detailing CRUD operations here. I will demonstrate how to implement this component.

Open class **BLFactory** and write method **CreateTransactionEmployeeDemoBL** which will create instance of **TransactionDemoBL** and return to method calling from webform.

Instead of simply create & return the instance, here we need to register **Unity Interception** with business class & interface. The AF.Transaction is an AOP based component, hence **Unity Interception** is required. 

Below code needs to write in method **CreateTransactionEmployeeDemoBL**.


`var serviceUnity = new UnityContainer();`                                                          
`serviceUnity.AddNewExtension<Interception>();`                                                                    

`serviceUnity.RegisterType<ITransactionDemoBL, TransactionDemoBL>().Configure<Interception>().SetInterceptorFor<ITransactionDemoBL>(new InterfaceInterceptor());`                                    

`return serviceUnity.Resolve<ITransactionDemoBL>();`                                                     


Now open up interface **ITransactionDemoBL** and add below attribute to the methods. We need to maintain transaction for Insert/Update/Delete operations. hence we will add this attribute for these methods only.


`[AFTransaction(TransactionOperationScope.Required)]`                                                     
`Result AddEmployee(TransactionEntity employeeData);`                                                        



`[AFTransaction(TransactionOperationScope.Required)]`                                                   
`Result UpdateEmployee(TransactionEntity employeeData);`                                                  


`[AFTransaction(TransactionOperationScope.Required)]`                                                     
`Result DeleteEmployee(Guid empID);`                                                          


It is done. The framework will maintain transaction even for Distributed database operations as it support DTC.

### How it works ?

If any exception occur in business layer method or child method, then Transaction automatically rollback. Else Transaction committed, condition exception is not killed.

### Transaction with WCF service

Add another webform **WCFTransactionDemo.aspx** in web project. Add WCF service project in solution. Now UI will not directly connect Business layer, instead it call WCF service and WCF service connect Business layer.

Add below class & interfaces
1) IWCFTransactionDemo in WCF project
2) WCFTransactionDemo.svc in WCF project
3) WCFTransactionEntity in DTO project

Here, we will implement Transaction in WCF service. Add **AFTransactionContract** in method of **IWCFTransactionDemo**


`[AFTransactionContract(TransactionOperationScope.Required)]`                                               
`[OperationContract]`                                                                    
`[FaultContract(typeof(Result))]`                                                              
`Result AddEmployee(WCFTransactionEntity employeeData);`                                                    

`[AFTransactionContract(TransactionOperationScope.Required)]`                                             
`[OperationContract]`                                                        
`Result UpdateEmployee(WCFTransactionEntity employeeData);`                                          

`[AFTransactionContract(TransactionOperationScope.Required)]`                                   
`[OperationContract]`                                                        
`Result DeleteEmployee(Guid empID);`                                                                        


It is done. **AFTransactionContract** supports distributed transaction.
Please note, *Unity Interception* is not required for **AFTransactionContract**. 

### How it works ?

If any exception occur in WCF service method or child method, then Transaction automatically rollback. Else Transaction committed, condition exception is not killed. 

There is an another way to handle Transaction with WCF service, instead of depend on exception. Return any object which contain bool property *IsValid*. If this property set to true, then Transaction committed and if set to false then Transaction rollback.

### What about WebAPI

For WebAPI , create a class and inherit **ActionFilterAttribute**. Override method **OnActionExecuting** and **OnActionExecuted**. The first method will execute before execution of the Action and second method will execute post execution of Action. Start transaction in first method and Commit/Rollback transaction in second method. 


`public override void OnActionExecuting(ActionExecutingContext filterContext)`                             
`{`                                                                                   
`AFTransactionManager.BeginTransaction(TransactionOperationScope.Required);`                             
`}`                                                                 



`public override void OnActionExecuted(ActionExecutedContext filterContext)`                            
`{`                                                                                               
`if (filterContext.Exception == null)`                                                                    
`AFTransactionManager.CommitTransaction(TransactionOperationScope.Required);`                                 
`else`                                                                                                          
`AFTransactionManager.RollBackTransaction(TransactionOperationScope.Required);`                                
`}`                                                                                              


The **AFTransactionManager** allow to handle transaction manually. i.e **Begin Transaction**, **Commit Transaction** & **RollBack Transaction**. Hence it can be used with other Dot net technologies as well.

**TransactionOperationScope**

Different  options available in this framework are.

**Required** -If any transaction exist then it will join with that transaciton otherwise create new one.

**RequiredNew** - When select this option a new transaction is always created. This transaction is independent with its outer transaction.

**Supported** - If transaction exist, then it support that. 

**NotRequired** - When select this option, no transaction will be created. Even transaction already exist.

**If you have any comments or suggestions, Please write to : skc.chy@gmail.com with subject line : AF.Transaction**
