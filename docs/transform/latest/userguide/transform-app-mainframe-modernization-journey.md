

# High-level overview of mainframe modernization journey

Modernizing mainframe applications to AWS is typically achieved in four phases: (a) assess, (b) mobilize, (c) migrate and modernize, and (d) operate, optimize, and innovate. Each of these phases are further described in detail with goals and associated activities to support your modernization journey.

**Topics**
+ [Phase 1: Assess](#transform-app-mainframe-modernization-journey-assess)
+ [Phase 2: Mobilize](#transform-app-mainframe-modernization-journey-mobilize)
+ [Phase 3: Migrate and modernize](#transform-app-mainframe-modernization-journey-migrate)
+ [Phase 4: Operate, optimize, and innovate](#transform-app-mainframe-modernization-journey-operate)

## Phase 1: Assess
<a name="transform-app-mainframe-modernization-journey-assess"></a>

**Goal:** To understand your modernization readiness and develop initial modernization plans.

With AWS Transform you can evaluate your mainframe applications, infrastructure, and operations to determine the right modernization approach for your business needs.

**Note**  
Each phase contains a list of all possible activities you can do when modernizing your mainframe application. You can skip some of the activities that don't align with your use-case or goals.

### Activities
<a name="transform-app-mainframe-modernization-journey-assess-activities"></a>
+ Start with an informal conversation about the modernization and work on opportunity qualification by getting the right people in the room
+ Determine opportunity qualification
+ Do a first-call presentation with application dependency mapping plan and application architecture
+ Determine ROM (Rough order of magnitude) that includes infrastructure cost during migration, migration labor, post-production costs, project duration
+ Rapid portfolio detection:
  + Execute pattern & tool guidance assessment
  + Do a source code analysis
  + Identify proof of concept (POC) candidates
+ Create technical enablement training:
  + Immersion days
  + Workshops with general topics
+ Create a Migration readiness assessment (MRA) report for large mainframe modernization projects or new AWS customers
+ Create a statement of work for Mobilize phase

## Phase 2: Mobilize
<a name="transform-app-mainframe-modernization-journey-mobilize"></a>

**Goal:** To build foundation and validate approach through successful proof of concept or pilot modernizations.

With the mobilize phase, you can establish the necessary frameworks, tools, and processes to support mainframe modernization at scale.

### Activities
<a name="transform-app-mainframe-modernization-journey-mobilize-activities"></a>
+ Kick off the modernization plan with a pilot and the identified POC:
  + Analyze the pilot and set up the code for modernization
  + Build and test the pilot modernized data
  + Deliver results and review the pilot to create a detailed solution for larger data modernization
+ For platform:
  + Create a security, compliance, and monitoring plan
  + Set up landing zone environments with AWS mainframe landing zone and account structure
  + Determine architecture infrastructure, application, integration, and more
+ Think about people and processes:
  + Cloud Center of Excellence is a good resource
  + Operation model
+ Create a comprehensive portfolio analysis for different application scenarios:
  + Comprehensive discovery that includes high-level documentation
  + Decomposition plan (for all applications)
  + Pattern and tool guidance for all applications
  + Come up with an initial modernization and migration plan
+ Create a detailed solution considering pilot, platform, people and processes, and comprehensive portfolio analysis
+ Determine the business case
+ Complete successful pilot with solution for the statement of work for next phase

## Phase 3: Migrate and modernize
<a name="transform-app-mainframe-modernization-journey-migrate"></a>

**Goal:** To complete modernization and migration within planned timeline and budget.

During this phase, you can migrate and modernize your mainframe applications and data to AWS.

### Activities
<a name="transform-app-mainframe-modernization-journey-migrate-activities"></a>
+ Allocate resources to the production-ready application code
+ Review and analyze the design using existing documentation or by interviewing subject matter experts (SMEs)
+ Define test scenarios
+ Set up modernization environments with appropriate runtime, databases, and third-party software
+ Migrate and modernize source code and data:
  + You can modernize your application iteratively based on business domains in the application codebase
  + You can build modernized applications from approved requirements with the [modernization build agent](transform-app-mainframe-build-agent.md) (preview)
  + Scale modernization environments as needed to support your modernization workloads
+ Establish CI/CD (continuous integration, continuous delivery) pipeline
+ Migrate selected workloads to initiate your modernization.
+ Transfer application programs and adjust environment scaling as needed:
  + You can scale the environments up or down depending on your need
  + Modernize work packages by running code sanity tests
  + Resynchronize with source code as necessary
+ Run comprehensive testing and verify your migration:
  + Collect initial state data
  + Record test scenarios on mainframe
  + Stage environment, application, and data
  + Execute test scenarios on the cloud
  + Compare source and target test results
  + Build automated test scenario execution pipelines
  + Generate KPIs and reports
+ Validate your data for production setup
+ Validate your progress by:
  + Running integration and system testing
  + Running performance testing
  + Running user acceptance testing
  + Running HA/DR testing
+ Define a roll-out plan with application owner and create a plan for training and knowledge transfer
+ Consider the cutover and execute production cutovers
+ Establish sustained support for post-production activities such as operations, monitoring, capability planning, and warranty for application functions

## Phase 4: Operate, optimize, and innovate
<a name="transform-app-mainframe-modernization-journey-operate"></a>

**Goal:** To support operational excellence and continuous improvement of modernized applications.

After modernization, you can optimize your applications' performance, security, and costs while leveraging AWS services for innovation.

### Activities
<a name="transform-app-mainframe-modernization-journey-operate-activities"></a>
+ Monitor application for:
  + Performance metrics
  + Security practices 
  + Compliance guidelines 
  + Costs
+ Logging details
+ Manage application operations:
  + Infrastructure management
  + Transactions and job management
  + Runtime environment support
+ Application optimization and modernization
+ Application development and maintenance:
  + Coding IDE
  + Build
  + Integration
  + Testing
  + Deployment