## What is Maker-Checker?

As stated in Wikipedia:

"_Maker-checker (or Maker and Checker, or 4-Eyes) is one of the central principles of authorization in the information systems of financial organizations.The principle of maker and checker means that for each transaction, there must be at least two individuals necessary for its completion. While one individual may create a transaction, the other individual should be involved in confirmation/authorization of the same. Here the segregation of duties plays an important role. In this way, strict control is kept over system software and data, keeping in mind functional division of labor between all classes of employees._"

## Support for different BPMN workflow engines

Currently OE-Workflow Engine and Activiti are supported.
Refer for [Activiti Endpoints](activiti-endpoints).

> **Note:** We are exploring the possibility of supporting other bpmn engines like `jBPM` using generic models.

## Flow Chart:
![Image](images/workflowIntegrationFlowchart.png)

## What you will need?

* You need to know [How to create a model](https://www.oecloud.io/guide/createmodel).
* Basic understanding of [BPMN2.0](http://www.omg.org/spec/BPMN/2.0/).

## Model Definition Overview:

Below is the definition of a model, which we will use for our demo.

Schema of `Product` Model:

```javascript
{
    "name": "Product",
    "base": "BaseEntity",
    "strict": false,
    "plural": "Products",
    "idInjection": true,
    "options": {
        "validateUpsert": true
    },
    "properties": {
        "code": {
            "type": "string"
        },
        "name": {
            "type": "string"
        },
        "category": {
            "type": "string"
        },
        "price": {
            "type": "number"
        },
        "offeredSince": {
            "type": "date"
        },
        "active": {
            "type": "boolean"
        },
        "description": {
            "type": "string"
        }
    }
}
```
## How to Create a model, and attach a workflow to it

Follow this [Workflow Creation Guide](how-to-use-workflow) to create a workflow and attach it to a model.

**Workflow Model applied on Product model**

![Image](images/maker-checker/product-workflow-diagram.png "Workflow diagram for Product model")

> **Note:** To make your own workflow you should have knowledge of `BPMN2.0` and OE-Workflow Modeler.

## How to Configure a model to attach the workflow

To configure any model to use workflow, we have to do a POST on an API `[/workflowManagers/workflow]` of workflowManager model.

**Sample Data for oe-workflow Engine [POST /workflowManagers/workflow](http://localhost:3000/explorer/#!/workflowManagers/workflow)**

```json
  {
    "modelName" : "Product",
    "workflowBody" : {
      "workflowDefinitionName": "productWorkflow"
    },
    "operation" : "create",
    "wfDependent" : true
  }
```
> **Note:** `workflowBody` contains the name of the workflow along with other optional params which will be used to create Process Instances when data is created in the model.

Similarly POST on /Activiti_Manager/workflow to attach workflow with activiti engine.

```json
  {
    "modelName" : "Product",
    "workflowBody" : {
        "processDefinitionKey": "productWorkflow"
      },
    "operation" : "create",
    "wfDependent" : true
  }
```


User can configure it for update and delete also. Whenever there is any create or update or delete on the  model, it will create a `WorkflowInstance` in workflow engine for the configured `WorkflowDefinition`.

**Example**

```json
     {
        "modelName": "Product",
        "workflowBody" : {
            "workflowDefinitionName": "productWorkflow"
          },
        "operation" : "update",
        "wfDependent" : true
    }   

```

```json
     {
    "modelName": "Product",
    "workflowBody" : {
          "workflowDefinitionName": "productWorkflow"
        },
    "operation" : "delete",
    "wfDependent" : true
    }   

```
## Transition of Instance Data

When a workflow is attached to a model, the model instance goes through various stages, depending on what operation the workflow is attached and how it is attached(**wfDependent**={True/False}).

### Create
When a workflow is attached on create operation to a model, the posted model instance will be instantly visible if it does not depend on workflow(**wfDependent=false**). But if it is dependent on workflow, the posted data will only be visible after the execution of the workflow if it is accepted. In case of rejection, the instance will not be created.


![Image](images/workflow-data-visibility/CreateLifeCycle.png "Create Operation Life Cycle")


### Update
When a workflow is attached on update operation of a model, any changes to a model instance will be instantly visible if it is workflow independent(**wfDependent=false**). But if it is dependent on workflow, the posted changes will only be visible after the execution of the workflow if it is accepted. In case of rejection, the posted changes will not be reflected.


![Image](images/workflow-data-visibility/UpdateLifeCycle.png "Update Operation Life Cycle")

### Delete
When a workflow is attached on delete operation of a model, the deleted model instance will be deleted instantly(**_isDeleted=true**), if it is workflow independent(**wfDependent=false**). If there is a dependency on the workflow, the instance will only be deleted after the execution of the workflow if it is accepted. In case of rejection, the instance will not be deleted.


![Image](images/workflow-data-visibility/DeleteLifeCycle.png "Delete Operation Life Cycle")

## Demonstration of workflow instance from creation to completion

To create a record, use api - [POST /Products](http://localhost:3000/explorer/#!/Product/Product_create "To post data on Product model")

**Instance posted by USER**

````json

  {
        "code": "HC1001",
        "name": "Caffe Latte",
        "description": "Strong Blend Espresso filled up with...",
        "category": "",
        "id": "58b0111b317319fc3ad4131a" ,
        "price": 1.23,
        "offeredSince": "01-01-2012",
    }

````

**Imtermediate Instance**

```json

  {
    "id": "58b0111b317319fc3ad4131a" ,
    "code": "HC1001",
    "name": "Caffe Latte",
    "category": "",
    "price": 1.23,
    "offeredSince": "2011-12-31T18:30:00.000Z",
    "description": "Strong Blend Espresso filled up with...",
    "_createdBy": "user",
    "_createdOn": "2011-12-31T18:30:00.000Z",
    "_modifiedBy": "user",
    "_status": "private"
  }

```
**Final Data {Approved}**

```json

  {
        "id": "58b0111b317319fc3ad4131a" ,
        "code": "HC1001",
        "name": "Caffe Latte",
        "category": "",
        "price": 1.23,
        "offeredSince": "2011-12-31T18:30:00.000Z",
        "description": "Strong Blend Espresso filled up with...",
        "_createdBy": "user",
        "_createdOn": "2011-12-31T18:30:00.000Z",
        "_modifiedBy": "user",
        "_modifiedOn": "Strong Blend Espresso filled up with...",
        "_status": "public"
    }

```
> **Observation**
> `_status` changed to "public"



