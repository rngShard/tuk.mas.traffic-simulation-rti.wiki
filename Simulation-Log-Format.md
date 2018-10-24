Some general remarks:
- naming scheme of logs: `[logId]-[graphName]-[carAgent/plannerAgent/events].log`
- this all only assumes a single type of traveller agent (guy with personal car)
    - trains with schedule and all makes things exponentially more complex in network setting
- only 2 types of agents (car & planner; events as separate result from the planner)
- ts is of format what's returned by Python's `str(datetime.datetime.now())` (--> e.g. '2018-10-18 10:44:12.671912')
- !! first ts in carAgents.log MUST be the smallest throughout all logs (entry-point; spawn first agent)
- ! logs need to be ordered by time (inc.) !
  - > to init. animation setTimeouts, first line of carAgents.log is used
  - > queuing of paths for agents (where paths are saved by ts) are read in by iterating ofer ts-key of stored agentDataObj

---

# carAgents.log

`ts ; action (SPAWN/ENTER/REACH/DESPAWN) ; agentId ; <dep. on action>`

- ts ; SPAWN ; agentId ; spawnNode ; agentType
    - > agent types: *LOCAL* (only expected avg. linkVals), *SEMI_LOCAL* (acurate linkVals on neighboring links, avg for non-adjacent), *GLOBAL* (acurate linkVals all around)
    - > E.g.: 0; 2018-10-17:16.50.00 ; spawn ; 000 ; 5 ; LOCAL
- ts ; ENTER ; agentId ; linkEdgeFrom ; linkEdgeTo ; linkValue
    - > on enter, assumes static for agent during traverse, allows for visu. along edge
    - > note also: link values only change when agent enters the edge; this allows to display current actual link vals for display
    - > linkValue is time needed to traverse the edge (in ms)
- ts ; REACH ; agentId ; node
    - > accum. nodes reached builds up agent path backlog
- ts ; DESPAWN ; agentId

# plannerAgent.log

- ` ts ; action (INIT/UPDATE/REROUTE); agentId ; routeNodes ; routeLinkValues`
    - > first entry in routeNodes-list is the node currently on (making the last the goal node)
    - > routeLinkValues have one entry less than routeNodes 
    - > routeLinkValues-list of ms values as of time of computing shortest path
      - note that SEMI_LOCAL and GLOBAL agents will update their routeLinkValues at each edge (update due to new link vals, not necessarily reroute with new route nodes)

# events.log

- `ts ; listOfEdges ; factor`
    - > indicates global event which changes the network graph (and as such is thrown in planner agent, as this is the one utilizing the network graph to give up-to-date directions to the non-LOCAL carAgents)
    - > use global events to slowing a list of vertices down by a specified factor [0,1)
    - listOfEdges has form _(fromId-toId),(fromId-toId),..._
