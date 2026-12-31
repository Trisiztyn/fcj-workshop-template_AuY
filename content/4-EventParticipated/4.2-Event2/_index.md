---
title: "Cloud Mastery"
menuTitle: "Event 2"
date: 2026-11-14
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

On November 14, 2026, I attended **Cloud Mastery**, where I learned how companies use **Amazon Bedrock AgentCore** to connect AI agents to existing business systems.

## Event experience

My favorite part was the Q&A. Each answer sparked another question, and for a while it felt as though the conversation **would never end**. I especially enjoyed how practical the students’ questions were, ranging from what to learn first for a career in cloud computing to the technical details of running cloud systems.

The students brought the same enthusiasm to the closing quiz. It gave us a chance to see how much we remembered from the session.

## A customer support example

One scenario made me think about who decides what an agent should do. If the system cannot find a customer’s order, should the agent ask for the order number again or involve a support specialist?

**AgentCore Runtime** manages compute, isolates sessions and scales the application. The development team still decides when to ask for more information, when to involve a support specialist and how to test each outcome.

## Technical highlights

- **Access to tools.** I learned to check who can send requests to the agent and, separately, which tools it can use on that person’s behalf. The example showed how AgentCore Gateway exposes APIs as tools through the Model Context Protocol (MCP) and works with AgentCore Identity to manage access.
- **Memory across sessions.** AgentCore Memory stores messages and session state in short-term memory. A background process can extract information such as a customer’s language preference for future conversations. I learned to distinguish a detail that matters for one order from a preference worth keeping.
- **Routing and approval.** In the Strands Agents example, a router directed requests to separate agents for policy questions, support tickets and web research. The ticket agent could draft a ticket, while the FastAPI application handled approval as a separate step.

## Enterprise examples

**Cox Automotive** used a common runtime across teams while limiting each agent’s permissions to its role. **Mobileye** faced a different constraint. Its ticketing system was unreachable from AWS, so a local service retrieved tickets and posted replies. The cloud agent used MCP tools to check live pipeline status, logs and errors.

## What I learned

The clearest example was a request to check the weather and calculate **10 + 10**. The trace in AgentCore Observability showed two model calls, a weather lookup and a calculator call. The request took about **6.38 seconds**, of which the calculator used just **0.04 seconds**. For this request, I would investigate the time spent on model calls first.

The same example also showed me the difference between **observing** a run and **evaluating** it. A trace can confirm that both tools ran. To judge the answer, I would check whether it reported the weather returned by the tool and gave the correct sum of 20.

## Connection to my internship

I can apply that distinction to **MARSTRIAGE-AI**. A job ID lets me follow an image through processing and check that all 13 output files arrived. To assess the prediction, I would compare the segmentation overlay with the original image. A job can finish successfully even if the predicted outline follows a shadow instead of the edge of a rock.

## Event photo

![Students attending Cloud Mastery on November 14, 2026](../../../static/images/4-EventParticipated/event-2.png)
