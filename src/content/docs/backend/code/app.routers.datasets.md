---
title: app.routers.datasets
---

<!-- markdownlint-disable -->

<a href="../../../../../../app/routers/datasets.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `app.routers.datasets`





---

<a href="../../../../../../app/routers/datasets.py#L33"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_all_datasets`

```python
get_all_datasets()
```






---

<a href="../../../../../../app/routers/datasets.py#L62"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `create_dataset`

```python
create_dataset(dataset: DatasetCreate)
```






---

<a href="../../../../../../app/routers/datasets.py#L75"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_dataset`

```python
get_dataset(name: str)
```






---

<a href="../../../../../../app/routers/datasets.py#L105"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `delete_dataset`

```python
delete_dataset(name: str)
```






---

<a href="../../../../../../app/routers/datasets.py#L124"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `upload_to_dataset`

```python
upload_to_dataset(name: str, file: UploadFile = File(PydanticUndefined))
```






---

<a href="../../../../../../app/routers/datasets.py#L151"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `init_chunked_dataset_upload`

```python
init_chunked_dataset_upload(name: str, body: ChunkedUploadInitRequest)
```






---

<a href="../../../../../../app/routers/datasets.py#L166"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `upload_dataset_chunk`

```python
upload_dataset_chunk(
    name: str,
    upload_id: str = Form(PydanticUndefined),
    chunk_index: int = Form(PydanticUndefined),
    file: UploadFile = File(PydanticUndefined)
)
```






---

<a href="../../../../../../app/routers/datasets.py#L183"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `complete_chunked_dataset_upload`

```python
complete_chunked_dataset_upload(
    name: str,
    body: ChunkedUploadCompleteRequest,
    background_tasks: BackgroundTasks
)
```






---

<a href="../../../../../../app/routers/datasets.py#L209"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_chunked_dataset_upload_status`

```python
get_chunked_dataset_upload_status(name: str, upload_id: str)
```






---

<a href="../../../../../../app/routers/datasets.py#L219"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `abort_chunked_dataset_upload`

```python
abort_chunked_dataset_upload(name: str, upload_id: str)
```






---

<a href="../../../../../../app/routers/datasets.py#L230"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_dataset_files`

```python
get_dataset_files(name: str)
```






---

<a href="../../../../../../app/routers/datasets.py#L264"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_dataset_labels`

```python
get_dataset_labels(name: str)
```






---

<a href="../../../../../../app/routers/datasets.py#L276"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `update_dataset_labels`

```python
update_dataset_labels(name: str, labelsmap: List[dict])
```






---

<a href="../../../../../../app/routers/datasets.py#L287"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `update_worklist_mode`

```python
update_worklist_mode(name: str, body: WorklistModeUpdate)
```






---

<a href="../../../../../../app/routers/datasets.py#L301"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_survey_schema`

```python
get_survey_schema(name: str)
```






---

<a href="../../../../../../app/routers/datasets.py#L310"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `update_survey_schema`

```python
update_survey_schema(name: str, body: dict)
```






---

<a href="../../../../../../app/routers/datasets.py#L321"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `validate_formio_submission`

```python
validate_formio_submission(schema_components: list, submission_data: dict)
```






---

<a href="../../../../../../app/routers/datasets.py#L345"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_survey_response`

```python
get_survey_response(
    name: str,
    label_path: Optional[str] = None,
    case_name: Optional[str] = None,
    token: Optional[str] = None
)
```






---

<a href="../../../../../../app/routers/datasets.py#L372"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `submit_survey_response`

```python
submit_survey_response(
    name: str,
    body: dict,
    label_path: Optional[str] = None,
    case_name: Optional[str] = None,
    token: Optional[str] = None
)
```






---

<a href="../../../../../../app/routers/datasets.py#L423"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `download_all_survey_responses`

```python
download_all_survey_responses(name: str)
```

Download all survey responses for a dataset as a JSON file. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
