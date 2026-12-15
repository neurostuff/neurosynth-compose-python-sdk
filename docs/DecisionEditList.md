# DecisionEditList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[DecisionEdit]**](DecisionEdit.md) |  | [optional] 
**metadata** | [**AgentActivityListMetadata**](AgentActivityListMetadata.md) |  | [optional] 

## Example

```python
from neurosynth_compose_sdk.models.decision_edit_list import DecisionEditList

# TODO update the JSON string below
json = "{}"
# create an instance of DecisionEditList from a JSON string
decision_edit_list_instance = DecisionEditList.from_json(json)
# print the JSON string representation of the object
print(DecisionEditList.to_json())

# convert the object into a dict
decision_edit_list_dict = decision_edit_list_instance.to_dict()
# create an instance of DecisionEditList from a dict
decision_edit_list_from_dict = DecisionEditList.from_dict(decision_edit_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


