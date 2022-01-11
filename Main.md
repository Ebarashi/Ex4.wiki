# Main.py

*__init__*

``self.client:`` communicate with the server


``self.agents:`` a list of agents we get after we load the agents


``self.pokemons:`` a list of pokemons we get after we load the pokemons


``self.gA:`` a GraphAlgo store the given graph.



*__def__*

``load_agents``
store the agents in a list after we read it from the json str and send each agent to the contructure in class ``Agent.py``



``add_agents``
add agents to the server in order to place them before the game starts  - strategic place i.e center point or on the src node of the edge that the most value pokemon on it 




``load_info``
load the game info into a class represent the game current state with all the information we got fron the server about the game



``load_pokemons``
store the pokemons in a list after we read it from the json str and send each pokemon to the contructure in class ``Pokemon.py``



``load``
use this function in order to be updated with the current server state.



``allocate``
Go through all the agents, in case one of the agents on a node, the function sends it to a function that will allocate the nearest pokemon and update the agent's dest accordingly.



``allocate_pok``
The function receives an agent and allocates to him the pokemon that the most closer to him and updates the agent's dest accordingly. pokemon that all ready grabbed will not allocate again then return to the server by the client function the next move the agent need to do in order to get the pokemon dest
