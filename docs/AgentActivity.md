# AgentActivity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**at** | **datetime** |  | [optional] 
**channel** | **str** |  | [optional] 
**agent** | [**AgentDeclared**](AgentDeclared.md) |  | [optional] 
**tool** | [**AgentDeclared**](AgentDeclared.md) |  | [optional] 
**push_id** | **str** |  | [optional] 
**id** | **int** |  | [optional] 
**user_id** | **str** |  | [optional] 
**method** | **str** |  | [optional] 
**path** | **str** |  | [optional] 
**status** | **int** |  | [optional] 
**record_type** | **str** |  | [optional] 
**record_id** | **str** |  | [optional] 
**client_id** | **str** | the Auth0 application of the token (azp) | [optional] 
**actor** | **str** | the on-behalf-of actor (act.sub), e.g. the MCP server | [optional] 
**api_key_id** | **str** |  | [optional] 

## Example

```python
from neurosynth_compose_sdk.models.agent_activity import AgentActivity

# TODO update the JSON string below
json = "{}"
# create an instance of AgentActivity from a JSON string
agent_activity_instance = AgentActivity.from_json(json)
# print the JSON string representation of the object
print(AgentActivity.to_json())

# convert the object into a dict
agent_activity_dict = agent_activity_instance.to_dict()
# create an instance of AgentActivity from a dict
agent_activity_from_dict = AgentActivity.from_dict(agent_activity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


