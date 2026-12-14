# MetaAnalysisJobResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**job_id** | **str** | Opaque identifier of the job, used to poll &#x60;/meta-analysis-jobs/{job_id}&#x60;. Treat it as an opaque string: its format is not part of the API. | [optional] 
**meta_analysis_id** | **str** | Identifier of the meta-analysis that was submitted. | [optional] 
**status** | **str** | Latest known status of the job, such as SUBMITTED, RUNNING, SUCCEEDED, FAILED, TIMED_OUT or ABORTED. | [optional] 
**status_url** | **str** | Path for polling this job&#39;s status. | [optional] 
**start_time** | **datetime** | When the run started. | [optional] 
**stop_time** | **datetime** | When the run stopped, once it has finished. | [optional] 
**error** | **str** | A message saying why the job did not succeed, when its status is FAILED, TIMED_OUT or ABORTED; null otherwise. | [optional] 
**logs** | [**List[MetaAnalysisJobLog]**](MetaAnalysisJobLog.md) | Log events of the run, reduced to their event names and the details listed in meta-analysis-job-log. | [optional] 
**created_at** | **datetime** | When the job was submitted. | [optional] 
**updated_at** | **datetime** | When the job&#39;s status was last refreshed. | [optional] 
**stale** | **bool** | Present and true when the latest status or logs could not be fetched and the last known state is returned instead. | [optional] 

## Example

```python
from neurosynth_compose_sdk.models.meta_analysis_job_response import MetaAnalysisJobResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaAnalysisJobResponse from a JSON string
meta_analysis_job_response_instance = MetaAnalysisJobResponse.from_json(json)
# print the JSON string representation of the object
print(MetaAnalysisJobResponse.to_json())

# convert the object into a dict
meta_analysis_job_response_dict = meta_analysis_job_response_instance.to_dict()
# create an instance of MetaAnalysisJobResponse from a dict
meta_analysis_job_response_from_dict = MetaAnalysisJobResponse.from_dict(meta_analysis_job_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


