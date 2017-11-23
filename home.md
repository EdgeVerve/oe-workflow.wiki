# OE Workflow Engine

oe-workflow is an BPMN 2.0 complaint Workflow Engine developed on oe-Cloud framework.

## What is BPMN2.0?

Business Process Model and Notation (BPMN) is a graphical representation for specifying business processes in a business process model. It is the standard in business process models.

OE-Workflow guides -

* [Getting started with OE-Workflow](getting-started)
    * [Why oe-workflow ?](getting-started#why-oe-workflow)
    * [Installing oe-workflow](getting-started#installing-oe-workflow)
    * [Setting up Development Environment](getting-started#setting-up-development-environment)
    * [Access oe-workflow modeler](getting-started#accessing-oe-workflow-modeler)
* [How to use a Basic Workflow](how-to-use-workflow)
* [Understanding Workflow Modeler](workflow-modeler)
    * [Tasks](workflow-modeler#1-tasks)
        * [Script Task](workflow-modeler#11-script-task)
        * [Service Task](workflow-modeler#12-service-task)
        * [User Task](workflow-modeler#13-user-task)
        * [Manual Task](workflow-modeler#14-manual-task)
    * [Gateways](workflow-modeler#2-gateways)
        * [Exclusive Gateway](workflow-modeler#21-exclusive-gateway)
        * [Inclusive Gateway](workflow-modeler#22-inclusive-gateway)
        * [Parallel Gateway](workflow-modeler#23-parallel-gateway)
        * [Event Gateway](workflow-modeler#24-event-based-gateway)
    * [Events](workflow-modeler#3-events)
        * [Start Event](workflow-modeler#31-start-event)
        * [End Event](workflow-modeler#32-end-event)
* [Configuring UserTask Forms](user-task-forms)
    * [Form Key](user-task-forms#configuring-form-key)
    * [Form Data](user-task-forms#configuring-form-data)
* [Workflow Versioning](workflow-versioning)
* [Workflow Recovery mechanism (Single Node)](workflow-recovery)
* [Cluster Readiness of OE-Workflow](cluster-readiness)

Advanced Workflow features -

* [Step Variables](step-variables)
* [Configuring Multi-Instance Loop Characteristics](configure-multi-instance)

Activiti-Integration guides -

* [How to configure oe-workflow with Activiti server](activiti-endpoints)
* [Activiti REST EndPoints](activiti-endpoints#activiti-api-mapping  )

Maker-Checker related guides -

* [Maker Checker Basics](maker-checker-basics)
* [Strategies to use Maker Checker for Related Models](related-strategies)
* [Access to *private* Instance of Maker Checker for Privileged Users/Roles](privileged-users-roles)