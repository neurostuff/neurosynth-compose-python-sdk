# AgentActivityEntry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**at** | **datetime** |  | [optional] 
**channel** | **str** |  | [optional] 
**agent** | [**AgentDeclared**](AgentDeclared.md) |  | [optional] 
**tool** | [**AgentDeclared**](AgentDeclared.md) |  | [optional] 
**push_id** | **str** |  | [optional] 

## Example

```python
from neurosynth_compose_sdk.models.agent_activity_entry import AgentActivityEntry

# TODO update the JSON string below
json = "{}"
# create an instance of AgentActivityEntry from a JSON string
agent_activity_entry_instance = AgentActivityEntry.from_json(json)
# print the JSON string representation of the object
print(AgentActivityEntry.to_json())

# convert the object into a dict
agent_activity_entry_dict = agent_activity_entry_instance.to_dict()
# create an instance of AgentActivityEntry from a dict
agent_activity_entry_from_dict = AgentActivityEntry.from_dict(agent_activity_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


