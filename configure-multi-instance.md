# Configuring Multi Instance Loop Characteristics in OE-Workflow

This guide will help you understand how to configure workflow for Multi-Instance execution and proper data passing.

Parameters | Definition
-----------|---------
Loop Cardinality        | Directly define how many times certain Task should execute, no explicit data-passing
Collection              | Defining collection of Objects to be passed to individual tasks/processes 
Element Variable        | Defining the name of property through which collection elements enters the task/process
Completion Condition    | Interrupt remaining instances of Multi Instance on completion condition


> Note : Task implies User Task, Sub-Process, Call-Activity, Service Task, Script Task, etc.  

### Loop Cardinality 
Loop cardinality is used when data passes to the task/process doesn't matter, and the only motive is fork multiple instances of the same Task or Sub Process. If a user defines, loop cardinality he is not required for configure collection & element variable. Loop cardinality will be dynamically evaluated, so one can point to process variable/ message holding the value.

Allowed syntax 
* 4
* ${number*2}

### Collection & Element Variable
**Collection** can be used when the user might require to instantiate tasks/sub-processes with specific input and for every entity specific payload needs to be passed. User has to define collection from process-variables, message which essentially should be an array of objects. Now for each instance of the multi instance these objects will be passes properly as payload. For a sub process, the payload will be passes as process variables within a property name that matches **Element Variable**. For a User Task, user can directly use the properties from within parameters like Users,Roles etc wherever dynamic evaluation holds assuming the variable is coming from process variable.

Allowed Syntax
* Collection :  pv("products")
> User can choose the collection from process-variables or message using pv("\*") / msg("\*") 
* Element Variable : product

> Additionaly an extra variable named *_iteration* is created and passed to instances of multi instance to define which element index it is acting upon.

### Completion Condition
Completion condition will be evaluated everytime any instance created via Multi Instance completes its execution. If the completion condition holds true, all the ongoing instances executing as part of Multi Instance will be interrupted. An example would be, say we have a parallel Multi-Instance User task that is assigned to 4 users, whose assignee list has been given as part of collection definition. In this case our completion condition might be continue the flow after half of the user tasks are completion, thus when 2 user tasks are complete the rest of the user tasks will be interrupted.

Following three additional properties are available to define in completion condition 
* nrOfInstances
* nrOfCompleteInstances
* nrOfActiveInstances

Allowed Syntax
* ${nrOfCompleteInstances/nrOfInstances >= 0.5 }
* ${count > 2} // assuming count is available from process-variables

## Basic Step By Step Guide 

* Fork **oe-demo-app** and create a Model named **Store** with the below definition.

```json
{
    "name": "Store",
    "plural": "stores",
    "base": "BaseEntity",
    "properties": {
        "name": {
            "type": "string",
            "required": true
        },
        "location": {
            "type": "string"
        },
        "products": {
            "type": [
                "object"
            ],
            "required": true
        }
    }
}
```
> Here we have a store name, store location & array of products as properties.

* Now, take below *WorkflowDefinition* of Store Workflow as a bpmn File and drag onto Workflow Designer to save and deploy it with name **StoreWorkflow**. You can have a look at *Verify Expiration Date* task which is essentially a Call Activity with name **ProductWorkflow** which we will be deploying in the next step. Also, notice we have made this task Multi Instance Parallel and have given _Collection, Element-Variable_ details. Also given is _CompletionCondition_ which states if half of the processes with *Product Expirate Date* task completes we can _interrupt_ the rest. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn2:definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:bpmn2="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI" xmlns:dc="http://www.omg.org/spec/DD/20100524/DC" xmlns:di="http://www.omg.org/spec/DD/20100524/DI" xmlns:camunda="http://camunda.org/schema/1.0/bpmn" id="sample-diagram" targetNamespace="http://bpmn.io/schema/bpmn" xsi:schemaLocation="http://www.omg.org/spec/BPMN/20100524/MODEL BPMN20.xsd">
  <bpmn2:process id="Process_1" name="StoreWorkflow" isExecutable="false">
    <bpmn2:startEvent id="StartEvent_1" name="Init Store">
      <bpmn2:outgoing>SequenceFlow_1pzfqts</bpmn2:outgoing>
    </bpmn2:startEvent>
    <bpmn2:sequenceFlow id="SequenceFlow_1pzfqts" sourceRef="StartEvent_1" targetRef="ScriptTask_00f3oph" />
    <bpmn2:endEvent id="EndEvent_0qrmnq0" name="Exit">
      <bpmn2:incoming>SequenceFlow_0kw4tcx</bpmn2:incoming>
    </bpmn2:endEvent>
    <bpmn2:sequenceFlow id="SequenceFlow_1976goq" sourceRef="ScriptTask_00f3oph" targetRef="CallActivity_0pxti1y" />
    <bpmn2:sequenceFlow id="SequenceFlow_0kw4tcx" sourceRef="CallActivity_0pxti1y" targetRef="EndEvent_0qrmnq0" />
    <bpmn2:callActivity id="CallActivity_0pxti1y" name="Validate Products" calledElement="ProductWorkflow">
      <bpmn2:incoming>SequenceFlow_1976goq</bpmn2:incoming>
      <bpmn2:outgoing>SequenceFlow_0kw4tcx</bpmn2:outgoing>
      <bpmn2:multiInstanceLoopCharacteristics camunda:collection="pv(&#34;products&#34;)" camunda:elementVariable="product">
        <bpmn2:completionCondition xsi:type="bpmn2:tFormalExpression"><![CDATA[${nrOfCompleteInstances/nrOfInstances >= 0.5 }]]></bpmn2:completionCondition>
      </bpmn2:multiInstanceLoopCharacteristics>
    </bpmn2:callActivity>
    <bpmn2:scriptTask id="ScriptTask_00f3oph" name="Validate Store Location" scriptFormat="javscript">
      <bpmn2:incoming>SequenceFlow_1pzfqts</bpmn2:incoming>
      <bpmn2:outgoing>SequenceFlow_1976goq</bpmn2:outgoing>
      <bpmn2:script>// Put required logic here</bpmn2:script>
    </bpmn2:scriptTask>
  </bpmn2:process>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Process_1">
      <bpmndi:BPMNShape id="_BPMNShape_StartEvent_2" bpmnElement="StartEvent_1">
        <dc:Bounds x="241" y="206" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="214" y="242" width="90" height="20" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="SequenceFlow_1pzfqts_di" bpmnElement="SequenceFlow_1pzfqts">
        <di:waypoint xsi:type="dc:Point" x="277" y="224" />
        <di:waypoint xsi:type="dc:Point" x="350" y="224" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="282.5" y="199" width="90" height="20" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNShape id="EndEvent_0qrmnq0_di" bpmnElement="EndEvent_0qrmnq0">
        <dc:Bounds x="721" y="206" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="694" y="242" width="90" height="20" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="SequenceFlow_1976goq_di" bpmnElement="SequenceFlow_1976goq">
        <di:waypoint xsi:type="dc:Point" x="450" y="224" />
        <di:waypoint xsi:type="dc:Point" x="524" y="224" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="477.5" y="199" width="90" height="20" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="SequenceFlow_0kw4tcx_di" bpmnElement="SequenceFlow_0kw4tcx">
        <di:waypoint xsi:type="dc:Point" x="624" y="224" />
        <di:waypoint xsi:type="dc:Point" x="721" y="224" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="642" y="199" width="90" height="20" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNShape id="CallActivity_0pxti1y_di" bpmnElement="CallActivity_0pxti1y">
        <dc:Bounds x="524" y="184" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="ScriptTask_00f3oph_di" bpmnElement="ScriptTask_00f3oph">
        <dc:Bounds x="350" y="184" width="100" height="80" />
      </bpmndi:BPMNShape>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</bpmn2:definitions>
```

* Now, take below _WorkflowDefinition_ of **ProductWorkflow** as a bpmn File and drag onto Workflow Designer to save and deploy it with name **ProductWorkflow**.
Note, We have a _UserTask_(Human Task) in this Workflow where essentially User verifies the _expiration date of the product_ is as mentioned on Store Instance.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn2:definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:bpmn2="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI" xmlns:dc="http://www.omg.org/spec/DD/20100524/DC" xmlns:di="http://www.omg.org/spec/DD/20100524/DI" xmlns:camunda="http://camunda.org/schema/1.0/bpmn" id="sample-diagram" targetNamespace="http://bpmn.io/schema/bpmn" xsi:schemaLocation="http://www.omg.org/spec/BPMN/20100524/MODEL BPMN20.xsd">
  <bpmn2:process id="Process_1" name="ProductWorkflow" isExecutable="false">
    <bpmn2:startEvent id="StartEvent_1" name="Product Init">
      <bpmn2:outgoing>SequenceFlow_0pkfpwj</bpmn2:outgoing>
    </bpmn2:startEvent>
    <bpmn2:sequenceFlow id="SequenceFlow_0pkfpwj" sourceRef="StartEvent_1" targetRef="ScriptTask_14goias" />
    <bpmn2:scriptTask id="ScriptTask_14goias" name="Verify Product Description" scriptFormat="javscript">
      <bpmn2:incoming>SequenceFlow_0pkfpwj</bpmn2:incoming>
      <bpmn2:outgoing>SequenceFlow_1we5x6i</bpmn2:outgoing>
      <bpmn2:script>// do some automated verification</bpmn2:script>
    </bpmn2:scriptTask>
    <bpmn2:sequenceFlow id="SequenceFlow_1we5x6i" sourceRef="ScriptTask_14goias" targetRef="UserTask_00f89h8" />
    <bpmn2:userTask id="UserTask_00f89h8" name="Verify Expiration Date" camunda:candidateUsers="judith">
      <bpmn2:incoming>SequenceFlow_1we5x6i</bpmn2:incoming>
      <bpmn2:outgoing>SequenceFlow_1l9js90</bpmn2:outgoing>
    </bpmn2:userTask>
    <bpmn2:endEvent id="EndEvent_00hodnb" name="Exit">
      <bpmn2:incoming>SequenceFlow_1l9js90</bpmn2:incoming>
    </bpmn2:endEvent>
    <bpmn2:sequenceFlow id="SequenceFlow_1l9js90" sourceRef="UserTask_00f89h8" targetRef="EndEvent_00hodnb" />
  </bpmn2:process>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Process_1">
      <bpmndi:BPMNShape id="_BPMNShape_StartEvent_2" bpmnElement="StartEvent_1">
        <dc:Bounds x="257" y="239" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="230" y="275" width="90" height="20" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="SequenceFlow_0pkfpwj_di" bpmnElement="SequenceFlow_0pkfpwj">
        <di:waypoint xsi:type="dc:Point" x="293" y="257" />
        <di:waypoint xsi:type="dc:Point" x="388" y="257" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="295.5" y="232" width="90" height="20" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNShape id="ScriptTask_14goias_di" bpmnElement="ScriptTask_14goias">
        <dc:Bounds x="388" y="217" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="SequenceFlow_1we5x6i_di" bpmnElement="SequenceFlow_1we5x6i">
        <di:waypoint xsi:type="dc:Point" x="488" y="257" />
        <di:waypoint xsi:type="dc:Point" x="593" y="257" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="495.5" y="232" width="90" height="20" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNShape id="UserTask_00f89h8_di" bpmnElement="UserTask_00f89h8">
        <dc:Bounds x="593" y="217" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="EndEvent_00hodnb_di" bpmnElement="EndEvent_00hodnb">
        <dc:Bounds x="804" y="239" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="777" y="275" width="90" height="20" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="SequenceFlow_1l9js90_di" bpmnElement="SequenceFlow_1l9js90">
        <di:waypoint xsi:type="dc:Point" x="693" y="257" />
        <di:waypoint xsi:type="dc:Point" x="804" y="257" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="703.5" y="232" width="90" height="20" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</bpmn2:definitions>
```

* Now, attach *StoreWorkflow* to **Store** Model on create. Note, keep wfDependent field as false.

* Now, _POST_ to **Store** Model with below data

```json
{
  "name": "Reliance Departmental Store",
  "location": "E City",
  "products": [
        {
            "name" : "colgate",
            "quantity" : "4",
            "expiry" : "01-01-2018"
        },
        {
            "name" : "pepsodent",
            "quantity" : "3",
            "expiry" : "01-06-2018"
        }
    ]
}
```
> This step will esentially create three processes, _1 parent level_ StoreWorkflow Process Instance and _2 child level_ ProductWorkflow Process Instances with 2 User Tasks in *judith* name for checking product expiration date.

* Now, Login as *judith* and fetch Tasks Model. Judith will have 2 tasks for her with 2 different products. In the formVariables, judith will see the property `product` which will identify for what product she is working upon.

* Now, Judith will _complete any one task_. Upon _completion_, we will see the other task will _interrupted_ and our workflow as a whole is complete. This happened because in the **completionCondition** we gave when half of the products are verified we want to complete our multi instance.