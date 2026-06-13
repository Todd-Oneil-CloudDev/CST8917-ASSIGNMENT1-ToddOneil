# Serverless Computing and Azure Durable Functions: A Critical Analysis

### Name: Todd O'Neil
### Student Number: 040573645
### Course Code: CST8917
### Date: June 2026

## Part 1: Summary of “Serverless Computing: One Step Forward, Two Steps Back”
### Main Arguement
This paper argues that while the rise of serverless computing, specifically the Function-as-a-Service (FaaS) model offered by platforms like AWS Lambda, represents a step forward for cloud accessibility. It simultaneously, introduces a set of deep technical limitations that make it unsuitable for many of the most important computing workloads.  

The "one step forward" is real: FaaS removes the burden of managing servers, automatically scales resources based on demand, and charges users only for the compute time they actually use. For simple, stateless tasks, this is a meaningful improvement. However, the authors contend that first-generation serverless platforms take "two steps back" by stripping away the capabilities that data-intensive, distributed, and stateful applications fundamentally need.  

The paper doesn’t reject serverless computing as a concept, but rather points out how it has been implemented and in some cases marketed, and call for the research community to build something better.  

### Key Limitations Identified
The authors identify some core limitations of first-generation FaaS platforms. First, execution time constraints. Functions are shutdown after a maximum of 15 minutes on most platforms, making them unsuitable for any workload that requires sustained, long-running computation.  

Second, communication and network limitations. According to the paper, a single cloud function averages only around 538 Mbps of throughput, far slower than a local disk. This bandwidth shrinks further as the number of parallel functions increases, creating a bottleneck when users need the most performance. Making it worse, functions are not directly addressable over a network, so they cannot communicate with each other directly.  

Third, the data shipping anti-pattern. Since functions cannot reach the data where it lives, data must be moved to wherever the function happens to run. This is the opposite of good distributed systems design, where code should travel to data, not the other way around. Fourth, limited hardware access. Functions cannot access GPUs, large amounts of memory, or specialized hardware, ruling them out for machine learning training, video processing, and similar workloads.  

Fourth, challenges for distributed computing. The inability to hold state or run for extended periods makes implementing distributed systems concepts like leader election or consensus, wildly expensive and slow. The authors demonstrated that leader election via cloud storage took over 16 seconds per round, and supporting a 1,000-node cluster would cost a minimum of $450 per hour just in storage access fees.

### Proposed Future Directions
The authors outline several characteristics they believe future cloud platforms must adopt.  

First, fluid code and data placement. The platform should be intelligent enough to move code to where data already lives, rather than forcing data to move to code.  

Second, support for long-running, addressable functions. Future serverless systems should allow functions to run indefinitely and communicate directly with one another, enabling true distributed coordination without expensive storage intermediaries.  

Third, "disorderly programming" models. Rather than assuming computations happen in a fixed order, future platforms should embrace programming models designed for the usually unpredictable distributed systems. The authors also call for varied hardware support. GPUs, large memory instances, specialized accelerators, and proper service level agreements that give developers real guarantees about performance.

## Part 2: Azure Durable Functions Deep Dive
### Orchestration Model
Azure Durable Functions extends standard Azure Functions by introducing a layered coordination model built around three specialized function types. The client function acts as the entry point (similar to an API gateway), receiving an external trigger, such as an HTTP request or a queue message, and starting a new orchestration instance (Microsoft Learn, 2026). The orchestrator function then takes over as the driver of the workflow. It defines the sequence of steps, calls out to other functions, waits for results, and manages branching logic. Finally, activity functions carry out the actual work, such as querying a database or calling an external service.  

This structure is quite different than basic FaaS, where each function operates in isolation with no regard of what came before or after. By separating coordination logic from execution logic, Durable Functions directly addresses the paper’s concern that standard serverless functions are ill-suited to multi-step, coordinated workflows.

### State Management
One of the paper’s largest criticisms is that FaaS functions are stateless by design, making them unsuitable for any workload that needs to remember what has happened. Azure Durable Functions resolves this through a combination of event sourcing and a checkpoint-and-replay mechanism. Rather than storing a snapshot of the current workflow state, the system records every event that has occurred, such as "Activity A completed" or "some external event received", in an Azure Storage history table (azure-elevate.hashnode.dev, 2025). 

When an orchestrator needs to resume after being paused or restarted, it replays this event log from the beginning, reconstructing its internal state deterministically without any information being lost (Microsoft Learn, 2026), similar to Kafka’s replay functionality. As the paper noted, the inability to maintain state across invocations was a major barrier. Durable Functions’ approach effectively sidesteps this constraint, enabling workflows that can run for days or weeks while surviving crashes and restarts.

### Execution Timeouts
The paper identified execution time limits, typically 5 to 15 minutes depending on the platform and pricing tier as a hard barrier for long-running workloads. Azure Durable Functions addresses this differently for each function type.  

Orchestrator functions are not bound by regular timeout rules, because they spend most of their time in a waiting state rather than actively consuming compute resources. They are only active during brief replay windows (Microsoft Learn, 2026).  

Activity functions, however, do remain subject to standard Azure Functions timeout rules, which default to 5 minutes on the entry-level Consumption plan but can be configured to be unlimited on higher-tier plans such as the Premium plan (Microsoft Learn, 2026).  

This is only a partial solution. Activity functions that involve genuinely long-running tasks still require careful architectural planning. Regardless, for most enterprise workflows, the orchestrator’s ability to wait indefinitely represents a sizable improvement over the hard limits the paper described.

### Communication Between Functions
The paper criticized standard FaaS platforms because functions cannot communicate directly with each other and must instead pass data through slow external storage services such as Amazon S3 or DynamoDB. 

Azure Durable Functions does not eliminate this dependency on storage, but it does manage it. Internally, the framework uses Azure Storage queues to coordinate messages between orchestrators and activity functions. Work-item queues send tasks to activity functions, and control queues return results back to the orchestrator (Microsoft Learn, 2026). 

From a developer standpoint, this feels like direct function-to-function communication. However, at the infrastructure level, storage is still the intermediary (azure-elevate.hashnode.dev, 2025). This means the paper’s underlying concern about latency introduced by through-storage communication is not really resolved, it’s instead hidden away. For most business workflows this is acceptable, but latency-sensitive applications will still feel the constraint.

### Parallel Execution (Fan-Out / Fan-In)
The paper expressed concern that standard FaaS platforms make distributed computing patterns unnecessarily difficult to implement reliably. Azure Durable Functions addresses this through a built-in fan-out/fan-in pattern that allows an orchestrator to launch many activity functions in parallel and then wait for all of them to complete before aggregating the results (Microsoft Learn, 2026). 

According to Microsoft documentation, this pattern handles parallelization and coordination automatically, without needing developers to build their own queue management or distributed coordination logic (Microsoft Learn, 2026). Aa example is processing a large batch of files. Rather than handling them one at a time, an orchestrator fans out to hundreds of parallel activity functions, then fans back in once all uploads are complete. This directly addresses the paper’s concern about distributed computing being impractical in FaaS environments. A side note though is that at very large scale, the underlying storage infrastructure as stated earlier can still become a bottleneck.

## Part 3: Critical Evaluation
### Limitations That Remain Unresolved
Despite the progress Azure Durable Functions have made, two of the paper’s core criticisms remain either unresolved or only partially addressed.

The first is the data shipping anti-pattern. The paper argued that moving data to where a function runs rather than sending the function to where the data already lives, is inefficient and against good distributed systems design. Azure Durable Functions doesn’t address this. Activity functions still execute on whatever compute instance the platform allocates, and data must be retrieved from wherever it is stored. There is no mechanism for the framework to figure out where data lives or to intelligently schedule a function to run physically close to a large dataset. For data-intensive workloads such as machine learning or large-scale analytics, this constraint means that Durable Functions still faces the same I/O problem the paper described, even if it hides the storage layer behind a cleaner developer interface.

The second unresolved limitation is hardware access. The paper criticized first-generation FaaS platforms for providing only generic compute, with no access to GPUs, large memory configurations, or specialized accelerators. Azure Durable Functions falls victim to this same constraint. It is built on top of standard Azure Functions, so it is limited to the compute environments that Azure Functions supports. GPU access and high-memory configurations are not available within the standard Azure Functions model, meaning that any workload requiring specialized hardware must be handled outside the framework entirely. This is still a meaningful gap, especially as machine learning workloads become increasingly central to enterprise applications.

### Verdict: Durable Functions To The Rescue?
Azure Durable Functions represents meaningful progress in the direction the paper suggested, but it does not cover all the bases. It would be unfair to call it a workaround. The problems it solves, stateful orchestration, long-running workflows, reliable parallel execution, and automatic checkpointing are real results. For the large class of enterprise applications that involve coordinating multi-step business processes, Durable Functions delivers exactly the kind of improvement the authors were calling for.

However, the paper’s deeper complaints were aimed at something larger. A serverless platform capable of handling distributed computing, machine learning, and data-intensive workloads at the systems level. In that case, Azure Durable Functions falls well short. It does not change the underlying architecture of FaaS, it just built coordination logic on top of it. The data shipping problem persists, hardware limitations persist, and the communication between functions, while developer-friendly, still relies on slower storage queues at the infrastructure level.

Like everything is software development it’s a trade-off. Azure Durable Functions solves some of the paper’s complaints. It is an excellent solution for coordination and statefulness workloads the paper identified and it shows a lot of progress. It lacks severely in its ability for distributed systems and data-intensive scenarios the paper cared most about.

Azure Durable Functions has it's uses, expecially in workflows that contain multi-step business processes. In that regard they certainly come to the rescue. However for more demanding workflows in the ever growing area of ML, AI, and massive data processing it isn't something to be called upon or relied on.  It's just not built for those types of workloads, and that's OK.  Not every service needs to be a solution for every type of workload, Durable Fucntions has it's place and what it does, it does very well.

### References
Microsoft Learn. (2026). Durable Functions types and features overview. Microsoft Azure Documentation. https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-types-features-overview

Microsoft Learn. (2026). Fan-out/fan-in scenarios in Durable Functions. Microsoft Azure Documentation. https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-fan-in-fan-out

Microsoft Learn. (2026). Azure Storage provider for Durable Functions. Microsoft Azure Documentation. https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-azure-storage-provider

Microsoft Learn. (2026). Durable timers in Durable Functions. Microsoft Azure Documentation. https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-timers

azure-elevate.hashnode.dev. (2025, February 12). A deep dive into Azure Durable Functions: Understanding the internal mechanics. https://azure-elevate.hashnode.dev/a-deep-dive-into-azure-durable-functions-understanding-the-internal-mechanics

Microsoft Learn. (2026). Azure Functions Premium Plan.
https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan?tabs=portal


### AI Disclosure Statement
Claude AI was used in this paper for spelling and gramatical errors.  I also used it to proof-read and compare this paper against the article to check if my explanations were sufficient, it gave some re-wording suggestions, but I found them to be too "jargony".