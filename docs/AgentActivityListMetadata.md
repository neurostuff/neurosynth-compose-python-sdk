# AgentActivityListMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_count** | **int** |  | [optional] 

## Example

```python
from neurosynth_compose_sdk.models.agent_activity_list_metadata import AgentActivityListMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of AgentActivityListMetadata from a JSON string
agent_activity_list_metadata_instance = AgentActivityListMetadata.from_json(json)
# print the JSON string representation of the object
print(AgentActivityListMetadata.to_json())

# convert the object into a dict
agent_activity_list_metadata_dict = agent_activity_list_metadata_instance.to_dict()
# create an instance of AgentActivityListMetadata from a dict
agent_activity_list_metadata_from_dict = AgentActivityListMetadata.from_dict(agent_activity_list_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


