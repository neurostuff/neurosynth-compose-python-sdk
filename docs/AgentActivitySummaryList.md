# AgentActivitySummaryList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[AgentActivitySummary]**](AgentActivitySummary.md) |  | [optional] 

## Example

```python
from neurosynth_compose_sdk.models.agent_activity_summary_list import AgentActivitySummaryList

# TODO update the JSON string below
json = "{}"
# create an instance of AgentActivitySummaryList from a JSON string
agent_activity_summary_list_instance = AgentActivitySummaryList.from_json(json)
# print the JSON string representation of the object
print(AgentActivitySummaryList.to_json())

# convert the object into a dict
agent_activity_summary_list_dict = agent_activity_summary_list_instance.to_dict()
# create an instance of AgentActivitySummaryList from a dict
agent_activity_summary_list_from_dict = AgentActivitySummaryList.from_dict(agent_activity_summary_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


