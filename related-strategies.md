# Strategies to use Maker Checker for Related Models

Standalone Maker Checker mixin allows Users to attach a Model to a particular Workflow on operations like Create, Update & Delete.

There is no _special_ _implementation_ as part of Mixin to handle cases like **Implicit Approval/Rejection** of Instances associated with Parent Model and Related Models on approval of a Single User Task associated with Workflow of Parent Model. Instead, the User has to create Separate Workflow from Parent Model and Related Models, and communicate via Signal Events of Workflow to achieve inter process communication (communication between workflows).

The following common scenarios around Maker Checker application on Related Models were observed :

* User wants to **Manually Approve/Reject** Parent Model and Related Model Instances.
  * **Same Workflow** attached to Related Models. Refer to [Case 2A](attach-workflow-related#attach-sameworkflow-to-related-models-1) for this scenario.
  * **Different Workflows** attached to the Related Models.This scenario is also straight forward. Refer to [Case 2B](attach-workflow-related#attach-different-workflows-to-related-models-1) for this scenario.

* User wants **Auto Approval/Rejection** of Related Model Instances in case the Parent Model Instance is approved/rejected.
  * **Same Workflow** attached to Related Models. Refer to [Case 1A](attach-workflow-related#attach-sameworkflow-to-related-models) for this scenario.
  * **Different Workflows** attached to the Related Models.This scenario is also straight forward. Refer to [Case 1B](attach-workflow-related#attach-different-workflows-to-related-models) for this scenario.

OE-Workflow provides with a Base-Workflow Template and Related-Workflow Template which can be used to achieve Auto-Approval/Rejection for Related Model Instances as part of Task completion of Parent Model.
> Note : Meanwhile, Related Model instances can also be approved individually.

## How to achieve Auto-Approval/Rejection via Workflow ?

### _Base-Workflow_ template attached to the _Parent Model_

![BaseWorkflow Overview](./images/maker-checker/BaseWorkflow01-Marked.png)

#### Base-Workflow Template elements : 
  * **CallActivity** - _Business_ _Logic_ for the Maker Checker process lies in this Element. We point to the Workflow by dynamically evaluating the CalledElement property which expects the Workflow Definition name to trigger the Sub Process.
  ![BaseWorkflow CallActivity](./images/maker-checker/BaseWorkflow02-Marked.png)
    > We pass the CallActivity Name while attaching the Workflow, through Process Variables.

  * **Finalize Transaction Connector** - This node actually updates the instance to `public` status. We conclude Parent Model transaction by using `_action` variable which will be populated through the Call Activity and passed on Workflow Instance of Base Workflow Template.

  * **Script Task** - Node was used to dynamically create Signal name which is used by the next Signal Throw Event Node. The logic used is take the id of the Parent Model Instance and append _approved_/_rejected_ based on `_action`.  
  ![BaseWorkflow Script Task](./images/maker-checker/BaseWorkflow03-Marked.png)
    > _SignalName_ will be later used to correlate Signals using foreign Key in Workflow instances of Related Models.

  * **Signal Throw Event** - This node is used to broadcast signal with Signal Reference Name to allow the Workflows waiting on the same Signal Reference.
  ![BaseWorkflow Signal Throw](./images/maker-checker/BaseWorkflow04-Marked.png)
    > As signals, dont have an associated payload, we used Signal Reference Name to correlate.

### _Related-Workflow_ template attached to the _Related Models_
![BaseWorkflow Overview](./images/maker-checker/RelatedWorkflow01-Marked.png)

#### Related-Workflow Template elements : 

  * **Script Task** - Node was used to dynamically create both Approval and Rejection Signal reference names, by first fetching the foreign key for this particular Model and appending approved/rejected. 
  ![BaseWorkflow CallActivity](./images/maker-checker/RelatedWorkflow02-Marked.png)

  * **CallActivity** - _Business_ _Logic_ for the Maker Checker process lies in this Element. We point to the Workflow by dynamically evaluating the CalledElement property which expects the Workflow Definition name to trigger the Sub Process.
  ![BaseWorkflow CallActivity](./images/maker-checker/RelatedWorkflow03-Marked.png)
    > We pass the CallActivity Name while attaching the Workflow, through Process Variables.

  * **Signal Catch Events** - Interrupting Signal Catch Events have been added to Boundary of Call Activity, which essentially means in case signal is recieved from the Parent Call Acitivity will interrupted and manual approval will no longer be applicable. 
  ![BaseWorkflow CallActivity](./images/maker-checker/RelatedWorkflow04-Marked.png)
  ![BaseWorkflow CallActivity](./images/maker-checker/RelatedWorkflow05-Marked.png)
  > Sameway, If CallActivity is completed first, Signals will no longer wait.

  * **Finalize Transaction Connector** - One of this node will complete the transaction, if Parent Approve Signal is recieved Auto Approve node will called, likewise for Parent Reject Signal. If the Call Activity itself completes, We will complete the transaction using the `_action` variable, to be shared by Call Activity.
  ![BaseWorkflow FT Approve](./images/maker-checker/RelatedWorkflow05-Marked.png)
  ![BaseWorkflow FT Manual](./images/maker-checker/RelatedWorkflow06-Marked.png)
  ![BaseWorkflow FT Reject](./images/maker-checker/RelatedWorkflow07-Marked.png)

## Working out an Example 

* We will be creating two file-based Models, PersonModel and EmailModel for demo in our oe application. PersonModel has **hasMany**,**belongsTo** relationship with EmailModel.

  Model Schema for _PersonModel_

  ```
  {
      "name": "PersonModel",
      "plural": "PersonModels",
      "base": "BaseEntity",
      "strict": true,
      "properties": {
          "name": {
              "type": "string",
              "required": true
          }
      },
      "relations": {
          "emails": {
              "type": "hasMany",
              "model": "EmailModel"
          }
      }
  }
  ```

  Model Schema for _EmailModel_

  ```
  {
      "name": "EmailModel",
      "plural": "EmailModels",
      "base": "BaseEntity",
      "strict": true,
      "properties": {
          "emailAddress": {
              "type": "string",
              "required": true
          }
      },
      "relations": {
          "person": {
              "type": "belongsTo",
              "model": "PersonModel"
          }
      }
  }
  ```

* Create a Basic Approval Workflow with just a UserTask and assign it a certain User. In our case, we assigned the UserTask to Tony as we are using CassiBank demo app. Deploy the Workflow with say, name as ApprovalWorkflow. 

* Now, we will attach workflow to Our Models. We will POST the below data to [/WorkflowManagers/workflows](http://localhost:3000/api/WorkflowManagers/workflows)

  ```
  {
      "modelName": "PersonModel",
      "workflowBody": {
        "workflowDefinitionName": "ApprovalWorkflow",
        "processVariables": {
            "foreignKey": "personModelId"
        }
        },
        "operation": "create",
        "wfDependent": true,
        "attachToRelatedModels": {
          "attachSameWorkflow": true,
          "implicitPost": true
      }
  }
  ```

  Response will show Workflow Mapping has been created for both Models to Template.
  ```
  {
    "err": [
      null,
      null
    ],
    "mappings": [
      {
        "engineType": "oe-workflow",
        "workflowBody": {
          "workflowDefinitionName": "BaseWorkflowTemplate",
          "processVariables": {
            "foreignKey": "personModelId",
            "CallActivityWorkflow": "ApprovalWorkflow"
          }
        },
        "modelName": "PersonModel",
        "actualModelName": "PersonModel",
        "operation": "create",
        "wfDependent": true,
        "id": "59889bf3310f438c18788e3c",
        "_type": "WorkflowMapping",
        "_createdBy": "judith",
        "_modifiedBy": "judith",
        "_createdOn": "2017-08-07T16:57:23.829Z",
        "_modifiedOn": "2017-08-07T16:57:23.829Z",
        "_version": "c9463a82-80ed-4453-b2c1-90da8666d04a"
      },
      {
        "engineType": "oe-workflow",
        "workflowBody": {
          "workflowDefinitionName": "RelatedWorkflowTemplate",
          "processVariables": {
            "foreignKey": "personModelId",
            "CallActivityWorkflow": "ApprovalWorkflow"
          }
        },
        "modelName": "EmailModel",
        "actualModelName": "EmailModel",
        "operation": "create",
        "wfDependent": true,
        "id": "59889bf3310f438c18788e3d",
        "_type": "WorkflowMapping",
        "_createdBy": "judith",
        "_modifiedBy": "judith",
        "_createdOn": "2017-08-07T16:57:23.833Z",
        "_modifiedOn": "2017-08-07T16:57:23.833Z",
        "_version": "b2f02998-17dd-4c15-9ad2-b84ca559b255"
      }
    ]
  }

  ```
> Because of `attachToRelatedModels` object properties, Workflow will automatically attached via Templates and `workflowDefinitionName` will be used as CallActivityName.

* Now, we will login as different User to make an Implicit POST. In our case, we login as judith.

  POST to [/PersonModels](http://localhost:3000/api/PersonModels)
  ```
  {
      "name": "user01",
      "emails": [
      {
          "emailAddress": "email01@ev.com"
      }, {
          "emailAddress": "email02@ev.com"
      }
      ]
  }
  ```

  Response will be as below, showing PersonModel Instance and the 2 EmailModel Instances all are in private state.

  ```
  {
    "name": "user01",
    "_delta": {},
    "_transactionType": "create",
    "_status": "private",
    "_isDeleted": false,
    "_version": "475ef223-2444-472c-97a4-438353adf4c8",
    "_type": "PersonModel",
    "_createdBy": "judith",
    "_createdOn": "2017-08-07T17:01:21.337Z",
    "_modifiedBy": "judith",
    "_modifiedOn": "2017-08-07T17:01:21.337Z",
    "_autoScope": {
      "tenantId": "default"
    },
    "_scope": [
      "tenantId:default"
    ],
    "id": "68090ca3-3e8e-43df-ad03-cc72bdb46861",
    "emails": [
      {
        "emailAddress": "email01@ev.com",
        "personModelId": "68090ca3-3e8e-43df-ad03-cc72bdb46861",
        "_delta": {},
        "_transactionType": "create",
        "_status": "private",
        "_isDeleted": false,
        "_version": "33529901-be85-4a59-977c-af8c6c4b2c15",
        "_type": "EmailModel",
        "_createdBy": "judith",
        "_createdOn": "2017-08-07T17:01:21.462Z",
        "_modifiedBy": "judith",
        "_modifiedOn": "2017-08-07T17:01:21.462Z",
        "_autoScope": {
          "tenantId": "default"
        },
        "_scope": [
          "tenantId:default"
        ],
        "id": "86946298-f25a-4b16-9214-427b63684bc6"
      },
      {
        "emailAddress": "email02@ev.com",
        "personModelId": "68090ca3-3e8e-43df-ad03-cc72bdb46861",
        "_delta": {},
        "_transactionType": "create",
        "_status": "private",
        "_isDeleted": false,
        "_version": "6466821b-86f2-47ab-af08-8133736871bc",
        "_type": "EmailModel",
        "_createdBy": "judith",
        "_createdOn": "2017-08-07T17:01:21.612Z",
        "_modifiedBy": "judith",
        "_modifiedOn": "2017-08-07T17:01:21.612Z",
        "_autoScope": {
          "tenantId": "default"
        },
        "_scope": [
          "tenantId:default"
        ],
        "id": "53c1f72b-415b-4e06-a4c4-3a52301602d7"
      }
    ]
  }
  ```

* Now login as Tony, to recieve Tasks generated as part of Workflow. We will see 3 Tasks generated from 3 workflows.

  GET [/Tasks](http://localhost:3000/api/Tasks)

  ```
  [
    {
      "name": "Approval",
      "status": "pending",
      "processTokenId": "b4fc6c3a-dc18-4c56-8fff-825c6770acd2",
      "candidateUsers": [
        "tony"
      ],
      "excludedUsers": [],
      "candidateRoles": [],
      "excludedRoles": [],
      "candidateGroups": [],
      "excludedGroups": [],
      "formVariables": {},
      "id": "59889ce1310f438c18788e48",
      "processInstanceId": "59889ce1310f438c18788e44",
      "_type": "Task",
      "_createdBy": "judith",
      "_modifiedBy": "judith",
      "_createdOn": "2017-08-07T17:01:21.702Z",
      "_modifiedOn": "2017-08-07T17:01:21.702Z",
      "_isDeleted": false,
      "_version": "c713f1af-69eb-493d-a95e-63a92e13b71a",
      "workflowInstanceId": "59889ce1310f438c18788e3f"
    },
    {
      "name": "Approval",
      "status": "pending",
      "processTokenId": "1750ccc8-d818-41bd-ac1a-be2737bc8fbc",
      "candidateUsers": [
        "tony"
      ],
      "excludedUsers": [],
      "candidateRoles": [],
      "excludedRoles": [],
      "candidateGroups": [],
      "excludedGroups": [],
      "formVariables": {},
      "id": "59889ce2310f438c18788e59",
      "processInstanceId": "59889ce1310f438c18788e54",
      "_type": "Task",
      "_createdBy": "judith",
      "_modifiedBy": "judith",
      "_createdOn": "2017-08-07T17:01:22.026Z",
      "_modifiedOn": "2017-08-07T17:01:22.026Z",
      "_isDeleted": false,
      "_version": "c8ef1686-0961-44d8-99cf-bdd582fdca89",
      "workflowInstanceId": "59889ce1310f438c18788e41"
    },
    {
      "name": "Approval",
      "status": "pending",
      "processTokenId": "1b8130ec-1f41-455a-894d-676d51609007",
      "candidateUsers": [
        "tony"
      ],
      "excludedUsers": [],
      "candidateRoles": [],
      "excludedRoles": [],
      "candidateGroups": [],
      "excludedGroups": [],
      "formVariables": {},
      "id": "59889ce2310f438c18788e5c",
      "processInstanceId": "59889ce2310f438c18788e5a",
      "_type": "Task",
      "_createdBy": "judith",
      "_modifiedBy": "judith",
      "_createdOn": "2017-08-07T17:01:22.101Z",
      "_modifiedOn": "2017-08-07T17:01:22.101Z",
      "_isDeleted": false,
      "_version": "cd0f5220-3468-457a-af5f-504bf4812b3f",
      "workflowInstanceId": "59889ce1310f438c18788e45"
    }
  ]
  ```

* We will take the First User Task and verify the task is associated with PersonModel by checking related WorkflowInstance. Now, we will complete this Task and provide our input as `_action`.

  POST to [/Tasks/{id}/complete](http://localhost:3000/api/Tasks/{id}/complete)
  with id : `59889ce1310f438c18788e48`
  ```
  {
    "pv" : {
      "_action" : "approved"
      }
  }
  ```

* We will again fetch Tasks and we will see the other two UserTasks have been interrupted as part of Workflow.

  GET [/Tasks](http://localhost:3000/api/Tasks)

  ```
  [
    {
      "name": "Approval",
      "status": "complete",
      "processTokenId": "b4fc6c3a-dc18-4c56-8fff-825c6770acd2",
      "candidateUsers": [
        "tony"
      ],
      "excludedUsers": [],
      "candidateRoles": [],
      "excludedRoles": [],
      "candidateGroups": [],
      "excludedGroups": [],
      "formVariables": {},
      "id": "59889ce1310f438c18788e48",
      "processInstanceId": "59889ce1310f438c18788e44",
      "_modifiedBy": "tony",
      "_modifiedOn": "2017-08-07T17:06:55.404Z",
      "_isDeleted": false,
      "_version": "c713f1af-69eb-493d-a95e-63a92e13b71a",
      "workflowInstanceId": "59889ce1310f438c18788e3f"
    },
    {
      "name": "Approval",
      "status": "interrupted",
      "processTokenId": "1750ccc8-d818-41bd-ac1a-be2737bc8fbc",
      "candidateUsers": [
        "tony"
      ],
      "excludedUsers": [],
      "candidateRoles": [],
      "excludedRoles": [],
      "candidateGroups": [],
      "excludedGroups": [],
      "formVariables": {},
      "id": "59889ce2310f438c18788e59",
      "processInstanceId": "59889ce1310f438c18788e54",
      "_type": "Task",
      "_createdBy": "judith",
      "_modifiedBy": "judith",
      "_createdOn": "2017-08-07T17:01:22.026Z",
      "_modifiedOn": "2017-08-07T17:06:55.782Z",
      "_isDeleted": false,
      "_oldVersion": "c8ef1686-0961-44d8-99cf-bdd582fdca89",
      "_version": "55ded06a-5746-44b4-a0f2-12768bf81371",
      "workflowInstanceId": "59889ce1310f438c18788e41"
    },
    {
      "name": "Approval",
      "status": "interrupted",
      "processTokenId": "1b8130ec-1f41-455a-894d-676d51609007",
      "candidateUsers": [
        "tony"
      ],
      "excludedUsers": [],
      "candidateRoles": [],
      "excludedRoles": [],
      "candidateGroups": [],
      "excludedGroups": [],
      "formVariables": {},
      "id": "59889ce2310f438c18788e5c",
      "processInstanceId": "59889ce2310f438c18788e5a",
      "_type": "Task",
      "_createdBy": "judith",
      "_modifiedBy": "judith",
      "_createdOn": "2017-08-07T17:01:22.101Z",
      "_modifiedOn": "2017-08-07T17:06:55.807Z",
      "_isDeleted": false,
      "_oldVersion": "cd0f5220-3468-457a-af5f-504bf4812b3f",
      "_version": "1cd10e10-40fb-4e6e-9f3f-1f99f0aa0ff1",
      "workflowInstanceId": "59889ce1310f438c18788e45"
    }
  ]
  ```

* As the Instances at this point will be `public`, we can use any account either Tony or Judith to fetch the PersonModel instance with EmailModel instances.

  GET [/PersonModels](http://localhost:3000/api/PersonModels) with include filter : `{ "include" : "emails" }`

  ```
  [
    {
      "name": "user01",
      "id": "68090ca3-3e8e-43df-ad03-cc72bdb46861",
      "_type": "PersonModel",
      "_createdBy": "judith",
      "_modifiedBy": "judith",
      "_createdOn": "2017-08-07T17:01:21.337Z",
      "_modifiedOn": "2017-08-07T17:06:55.529Z",
      "_isDeleted": false,
      "_oldVersion": "475ef223-2444-472c-97a4-438353adf4c8",
      "_version": "55de4440-6911-468d-864e-1a0dba534cc1",
      "_status": "public",
      "_delta": {},
      "emails": [
        {
          "emailAddress": "email02@ev.com",
          "id": "53c1f72b-415b-4e06-a4c4-3a52301602d7",
          "personModelId": "68090ca3-3e8e-43df-ad03-cc72bdb46861",
          "_type": "EmailModel",
          "_createdBy": "judith",
          "_modifiedBy": "judith",
          "_createdOn": "2017-08-07T17:01:21.612Z",
          "_modifiedOn": "2017-08-07T17:06:55.938Z",
          "_isDeleted": false,
          "_oldVersion": "6466821b-86f2-47ab-af08-8133736871bc",
          "_version": "74f978cd-0017-4ed0-954b-65afd45d07f9",
          "_status": "public",
          "_delta": {}
        },
        {
          "emailAddress": "email01@ev.com",
          "id": "86946298-f25a-4b16-9214-427b63684bc6",
          "personModelId": "68090ca3-3e8e-43df-ad03-cc72bdb46861",
          "_type": "EmailModel",
          "_createdBy": "judith",
          "_modifiedBy": "judith",
          "_createdOn": "2017-08-07T17:01:21.462Z",
          "_modifiedOn": "2017-08-07T17:06:55.932Z",
          "_isDeleted": false,
          "_oldVersion": "33529901-be85-4a59-977c-af8c6c4b2c15",
          "_version": "37dbab37-5db8-4d98-8360-fa77eaee5b32",
          "_status": "public",
          "_delta": {}
        }
      ]
    }
  ]
  ```

  > As the instances, are all approved our workflow have implicitly approved the Related Model Instances.