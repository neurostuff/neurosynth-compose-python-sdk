# MetaAnalysisJobLog


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**timestamp** | **float** | Epoch timestamp, in milliseconds, of the log event. | [optional] 
**message** | **str** | The log event, as a JSON-encoded object: &#x60;message&#x60; is the event name (for example &#x60;workflow.start&#x60;), and the object may also carry &#x60;meta_analysis_id&#x60;, &#x60;result_url&#x60; and &#x60;error&#x60;. No other details of the runner&#39;s log line are returned. A log line that is only an event name is returned as that name. | [optional] 

## Example

```python
from neurosynth_compose_sdk.models.meta_analysis_job_log import MetaAnalysisJobLog

# TODO update the JSON string below
json = "{}"
# create an instance of MetaAnalysisJobLog from a JSON string
meta_analysis_job_log_instance = MetaAnalysisJobLog.from_json(json)
# print the JSON string representation of the object
print(MetaAnalysisJobLog.to_json())

# convert the object into a dict
meta_analysis_job_log_dict = meta_analysis_job_log_instance.to_dict()
# create an instance of MetaAnalysisJobLog from a dict
meta_analysis_job_log_from_dict = MetaAnalysisJobLog.from_dict(meta_analysis_job_log_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


