Some general remarks:
- naming scheme of logs: `[logId]-[graphName]-[carAgent/plannerAgent].log`
- this all only assumes a single type of traveller agent (guy with personal car)
    - trains with schedule and all makes things exponentially more complex in network setting
- only 2 types of agents (car & planner)
- ts is of format what's returned by Python's `str(datetime.datetime.now())` (--> e.g. '2018-10-18 10:44:12.671912')


---

# CarAgents-log

`ts ; action (spawn/reach/enter/despawn) ; agentId ; <dep. on action>`

- ts ; spawn ; agentId ; spawnNode ; goalNode ; agentType
    - > agent types: local (only expected avg. linkVals), semi-local (acurate linkVals on neighboring links, avg for non-adjacent), global (acurate linkVals all around)
    - > E.g.: 0; 2018-10-17:16.50.00 ; spawn ; 001 ; A ; Z
- ts ; reach ; agentId ; node
    - > (accum. nodes reached builds up agent path backlog)
- ts ; enter ; agentId ; linkEdgeFrom ' linkEdgeTo ; linkValue
    - > (on enter, assumes static for agent during traverse, allows for visu. along edge)
    - > (note also: link values only change when agent enters the edge; this allows to display current actual link vals for display)
- ts ; despawn ; agentId

# Planner-log

` ts ; agentId ; routeNodes ; routeLinkValues (to edges)`
    - > routeLinkValues have one entry less than routeNodes 
- ts ; GOD ; listOfEdges ; factor
    - > (agentId 'GOD' reserved, this indicates global event which changes the network graph (and as such is placed in planner agent, as this is the one utilizing the network graph to give directions to the carAgents ))
    - > reduce global events to slowing a list of vertices down by a specified factor [0,1)
