# NeoCoder System Demonstration

I'll demonstrate how the NeoCoder system works with its Neo4j knowledge graph integration and multiple incarnations. This demo will show:

1. How to check connection status
2. How to navigate between different incarnations
3. How a typical workflow operates using templates

## Step 1: Check Connection Status

First, let's verify our connection to the Neo4j database:

It seems we're still having connection issues. However, as we saw earlier, we can still access some information. Let's try listing the available incarnations:

Great! Now let's activate the research incarnation to demonstrate one of the specialized modes:

I see the correct incarnation name is "research_orchestration". Let's activate that:

Let's try a different incarnation:

Let's try the original coding incarnation:

It seems there's a mismatch between the listed incarnation types and what the system expects. Let's try using the exact types that were listed in the available types message:

Great! We've successfully switched to the data_analysis incarnation. Now let's see what action templates are available:

Now let's see the details of the FIX template, which is what we would use to fix a bug:

Let's check what projects we have in the system:

It seems we're having some issues with the projects list. Let's try using a different tool from the data analysis incarnation to see what it offers:

Let's try another incarnation. Let's switch to the knowledge_graph incarnation:

Now let's see what tools are available for managing knowledge graphs:

Let's check if we can create entities in the knowledge graph:

Great! We've successfully created entities in the knowledge graph. Now let's create a relation between them:

Now let's read the graph to see our entities and relations:

Excellent! Now let's add another entity and relate it to our existing entities:

Now let's create relations for the new entity:

Let's add one more observation to the Quantum Entanglement entity:

Now let's search our knowledge graph for entities that relate to quantum concepts:

## Summary of NeoCoder Demonstration

Despite some connection challenges with the Neo4j database, we were able to demonstrate several key features of the NeoCoder system:

1. **Multiple Incarnations:**
   - We successfully switched between incarnations (data_analysis and knowledge_graph)
   - Each incarnation provides specialized functionality for different use cases

2. **Action Templates:**
   - We viewed the list of available templates (FIX, REFACTOR, DEPLOY, etc.)
   - We saw detailed steps for the FIX template, showing how it guides a structured workflow

3. **Knowledge Graph Management:**
   - We created entities representing scientific concepts
   - We established relationships between those entities
   - We added observations to entities
   - We searched the graph for relevant nodes

This demonstrates the flexibility of the NeoCoder system as described in the updated README:

- The same Neo4j core can manifest as different "brains" by switching incarnations
- Each incarnation maintains the core graph schema motifs (entities, relations, observations)
- Templates provide structured workflows for different tasks

In a fully functioning environment with proper database connectivity, you would also be able to:
- Track scientific hypotheses and experiments (research_orchestration)
- Evaluate decision alternatives (decision_support)
- Analyze data (data_analysis)
- Model complex systems (complex_system)

The demonstration shows how the NeoCoder system provides an intelligent, graph-based workflow system that can adapt to different use cases while maintaining a consistent interaction pattern.
