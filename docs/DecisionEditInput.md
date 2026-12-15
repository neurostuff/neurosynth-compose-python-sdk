# DecisionEditInput

One change a person made to a decision a tool made. For kind study, item is {stub_id, pmid} and before/after are the record's place on the curation board ({column_id, column, exclusion_tag_id, exclusion}). For kind analysis, item is {analysis_id, study_id, column, analysis_name, pmid} (the name and the study's PMID find the analysis again after its study is cloned) and before/after are {included}. item, before and after are at most 2 KB each.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** |  | 
**item** | **Dict[str, object]** |  | 
**before** | **Dict[str, object]** |  | [optional] 
**after** | **Dict[str, object]** |  | 
**decided_by** | **str** | the tool whose decision this changes, as provenance.managed.by names it | [optional] 
**note** | **str** | the person&#39;s reason, if they gave one | [optional] 

## Example

```python
from neurosynth_compose_sdk.models.decision_edit_input import DecisionEditInput

# TODO update the JSON string below
json = "{}"
# create an instance of DecisionEditInput from a JSON string
decision_edit_input_instance = DecisionEditInput.from_json(json)
# print the JSON string representation of the object
print(DecisionEditInput.to_json())

# convert the object into a dict
decision_edit_input_dict = decision_edit_input_instance.to_dict()
# create an instance of DecisionEditInput from a dict
decision_edit_input_from_dict = DecisionEditInput.from_dict(decision_edit_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


