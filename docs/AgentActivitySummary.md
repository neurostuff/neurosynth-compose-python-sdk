# AgentActivitySummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**record_type** | **str** |  | [optional] 
**record_id** | **str** |  | [optional] 
**writes** | **int** |  | [optional] 
**pushes** | **int** |  | [optional] 
**first** | [**AgentActivityEntry**](AgentActivityEntry.md) |  | [optional] 
**last** | [**AgentActivityEntry**](AgentActivityEntry.md) |  | [optional] 

## Example

```python
from neurosynth_compose_sdk.models.agent_activity_summary import AgentActivitySummary

# TODO update the JSON string below
json = "{}"
# create an instance of AgentActivitySummary from a JSON string
agent_activity_summary_instance = AgentActivitySummary.from_json(json)
# print the JSON string representation of the object
print(AgentActivitySummary.to_json())

# convert the object into a dict
agent_activity_summary_dict = agent_activity_summary_instance.to_dict()
# create an instance of AgentActivitySummary from a dict
agent_activity_summary_from_dict = AgentActivitySummary.from_dict(agent_activity_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


