# AgentActivityList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[AgentActivity]**](AgentActivity.md) |  | [optional] 
**metadata** | [**AgentActivityListMetadata**](AgentActivityListMetadata.md) |  | [optional] 

## Example

```python
from neurosynth_compose_sdk.models.agent_activity_list import AgentActivityList

# TODO update the JSON string below
json = "{}"
# create an instance of AgentActivityList from a JSON string
agent_activity_list_instance = AgentActivityList.from_json(json)
# print the JSON string representation of the object
print(AgentActivityList.to_json())

# convert the object into a dict
agent_activity_list_dict = agent_activity_list_instance.to_dict()
# create an instance of AgentActivityList from a dict
agent_activity_list_from_dict = AgentActivityList.from_dict(agent_activity_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


