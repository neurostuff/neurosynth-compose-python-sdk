# AgentDeclared

what the client said about itself; never verified

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**version** | **str** |  | [optional] 
**commit** | **str** |  | [optional] 

## Example

```python
from neurosynth_compose_sdk.models.agent_declared import AgentDeclared

# TODO update the JSON string below
json = "{}"
# create an instance of AgentDeclared from a JSON string
agent_declared_instance = AgentDeclared.from_json(json)
# print the JSON string representation of the object
print(AgentDeclared.to_json())

# convert the object into a dict
agent_declared_dict = agent_declared_instance.to_dict()
# create an instance of AgentDeclared from a dict
agent_declared_from_dict = AgentDeclared.from_dict(agent_declared_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


