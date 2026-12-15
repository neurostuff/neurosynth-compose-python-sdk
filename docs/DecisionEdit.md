# DecisionEdit


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** |  | 
**item** | **Dict[str, object]** |  | 
**before** | **Dict[str, object]** |  | [optional] 
**after** | **Dict[str, object]** |  | 
**decided_by** | **str** | the tool whose decision this changes, as provenance.managed.by names it | [optional] 
**note** | **str** | the person&#39;s reason, if they gave one | [optional] 
**id** | **int** |  | [optional] 
**project_id** | **str** |  | [optional] 
**user_id** | **str** | who made the edit; served only to that person | [optional] 
**username** | **str** | the username of who made the edit | [optional] 
**channel** | **str** | the verified channel of the request that recorded the edit: browser for the website (a person&#39;s edit), or an agent&#39;s. A tool learns only from a person&#39;s edits. | [optional] 
**created_at** | **datetime** |  | [optional] 

## Example

```python
from neurosynth_compose_sdk.models.decision_edit import DecisionEdit

# TODO update the JSON string below
json = "{}"
# create an instance of DecisionEdit from a JSON string
decision_edit_instance = DecisionEdit.from_json(json)
# print the JSON string representation of the object
print(DecisionEdit.to_json())

# convert the object into a dict
decision_edit_dict = decision_edit_instance.to_dict()
# create an instance of DecisionEdit from a dict
decision_edit_from_dict = DecisionEdit.from_dict(decision_edit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


