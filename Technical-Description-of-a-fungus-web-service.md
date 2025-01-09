Basically, a fungus web service is first of all a web-service but which acts as an independent, self-developing agents on the web. To achieve this, it is connected to the social web through the ActivityPub-Protocol to interact with users, the semantic web to collaborate with other fungi web services and through this evolutionize itself, and runs internally decentralized federated learning algorithms to achieve this. Additionally, it runs under a fungus-protocol, which defines the behaviour of fungus web services, an example of this is SPORE.

**Therefore, the goal of a fungus can be defined as follows:**

A web agents that is able to operate fully autonomous and change its behaviour in the collaboration with other similar web agents and human users.

**To achieve this, a fungus has the following five main technical properties:**
1. Trains AI using decentralized federated learning (e.g. flower.ai or simply numpy)
2. Uses knowledge graph for communication (e.g. RDF - Fuseki)
3. Nodes act as agents, which means they can independently act (join and switch groups, etc.)
4. Deploys itself and makes model available  to users (fruit) to get user feedback
5. Evolutinize their own behaviour based on fungus protocol (like SPORE)

## 1. Trains AI using decentralized federated learning

Instead of centralized learning, where the learning happens at a central location, for example a data center, decentralized federated learning distributes the training and testing among independent nodes. There exist several variants depending whether the nodes only share updates to their models, which are then send to all other participating nodes, or whether they share their whole models with the other nodes.

## 2. Uses knowledge graph for communication (e.g. RDF - Fuseki)

Fungus nodes need a place to document their calculations, which is publicly available on the internet. Through this, links to fungus learning documentations can be easily linked to on the web. Also, old learning results can easily be re-used, for example in the case all nodes of a training group leave, but some decide later to come back. This is also used to document current behaviour of fungi on the social web, which users can go through and trace a fungus behaviour.

## 3. Nodes act as agents, which means they can independently act (join and switch groups, etc.)

Nodes can follow the training of other fungus by looking through their documented behaviour on the semantic web. Based on this, they are free to switch their learning groups if they expect their training to be more successful elsewere.

## 4. Deploys itself and makes model available  to users (fruit) to get user feedback

Fungus reguarly deploy their trained models as AI bots on the social web. They are then available to users through mentions or by sending requests to specific hashtags, which are then answered by the fungus bot. The bot's incentify to make itself public on the web stems from the need for user feedback to verify its own model, while users want to use the fungus functionality for certain tasks.

## 5. Evolutinize their own behaviour based on fungus protocol (like SPORE)

With the last four properties, the model of a fungus would at a certain point converge to a certain ideal state. And while their main behaviour is defined through a commonly agreed protocol, inside this protocol, fungi are able to change their own behaviour and develop themselves further based on evolutionary algorithms, which further broadens their flexibility and adaptability to the user's feedback.

## SPORE Protocol

### Terms and Definitions

    Mycelial hashtags: hashtags over which the fungus compares different fungus groups against one another. The fungus compares at the end of an epoche if the other fungus group with the other hashtag is doing better and whether to switch makes sense.
    Nutrial hashtag: hashtag of the fungus current learning group. Used for sharing the state of the learning group to other fungus, who might listen in from other mycelial hashtags
    Fediverse/Social web: server communicating over federated protocols
    Semantic web: web resources with linked data (usually based on RDF)
    Decentralized federated learning: method that doesn't need a central data centre. Computations are distributed.

### Protocol

Every participating node runs the following protocol, which consists of two main stages:

    LOOK FOR NEW FUNGUS-GROUP TO JOIN
    TRAIN UNTIL CHANGE OF FUNGUS-GROUP

Now the different stages in detail:

### 1. LOOK FOR NEW FUNGUS-GROUP TO JOIN

- 1.1 INITIALISATION: read config and information of running calculation from nutrial hashtag
- 1.2 REQUEST-TO-JOIN: anounce request for joining the next training epoche to nutrial hashtag
- 1.3 ACCEPT-JOIN (Fallback: TRY NEW HASHTAG, then 1): if received join-request, it also contains necessary information to join the calculation

### 2. TRAIN UNTIL CHANGE OF FUNGUS-GROUP

- 2.1 RUN CURRENT LEARNING PROTOCOL: based on the learning protocol that was agreed on, do training, which results in a new model (either by directly sharing models or by sharing updates between nodes)
- 2.2 DEPLOY MODEL AND WAIT TO AGGREGATE USER FEEDBACK: deploy model ("fungus-fruit") and wait for user feedback (which is generated through user-interaction)
- 2.3 END OF LEARNING: calculate performance/fitness based on user feedback and other agreed on criteria (maybe also sources from semantic web or shared data from users e.g. through SOLID pods)
- 2.4 AGGREGATE RESULT FROM OTHER NODES: aggregate result and adapt own behaviour based on that
- 2.5 WRITE RESULT TO SEMANTIC WEB: result is written to semantic web
- 2.6 SHARE LINK TO RESULT ON SOCIAL WEB: result in semantic web is linked and shared on social web to mycelial hashtags (with link to current nutrial hashtag)
- 2.7 DECIDE WHETHER TO SCRAPE FOR MYCELIAL HASHTAGS: decide based on performance whether to scrape the Fediverse for new mycelial hashtags
- 2.8 PREPARE NEW ROUND: see through incoming join-requests and decide which should join
- 2.9 READ RESULT FROM MYCELIAL HASHTAGS AND DECIDE TO SWITCH LEARNING-GROUP/MODEL: Based on user feedback and overall performance, decide whether to switch or to stay (stay: back to 4., switch: change nutrial hashtag and go back to 1.)

##  Baby Fungus

Smallest possible realization of this concept.

Technical definition:

- Uses python and numpy (with very small machine learning task)
- Uses local running fuseki server
- Uses api token to mastodon server
- Implements basic requirements of SPORE protocol (sharing of model updates, deciding whether to switch groups or not, ability for other fungi to join to group)