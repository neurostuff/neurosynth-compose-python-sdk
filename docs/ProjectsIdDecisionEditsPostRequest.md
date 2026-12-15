# ProjectsIdDecisionEditsPostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**edits** | [**List[DecisionEditInput]**](DecisionEditInput.md) |  | 

## Example

```python
from neurosynth_compose_sdk.models.projects_id_decision_edits_post_request import ProjectsIdDecisionEditsPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ProjectsIdDecisionEditsPostRequest from a JSON string
projects_id_decision_edits_post_request_instance = ProjectsIdDecisionEditsPostRequest.from_json(json)
# print the JSON string representation of the object
print(ProjectsIdDecisionEditsPostRequest.to_json())

# convert the object into a dict
projects_id_decision_edits_post_request_dict = projects_id_decision_edits_post_request_instance.to_dict()
# create an instance of ProjectsIdDecisionEditsPostRequest from a dict
projects_id_decision_edits_post_request_from_dict = ProjectsIdDecisionEditsPostRequest.from_dict(projects_id_decision_edits_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


