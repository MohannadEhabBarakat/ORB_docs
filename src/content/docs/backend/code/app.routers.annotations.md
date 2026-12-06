---
title: app.routers.annotations
---

<!-- markdownlint-disable -->

<a href="../../../../../../app/routers/annotations.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `app.routers.annotations`




**Global Variables**
---------------
- **RRWEB_DIR**

---

<a href="../../../../../../app/routers/annotations.py#L19"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `create_annotation`

```python
create_annotation(data: AnnotationCreate)
```






---

<a href="../../../../../../app/routers/annotations.py#L36"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `upload_batch`

```python
upload_batch(
    by: str = Form(PydanticUndefined),
    dataset_name: str = Form(PydanticUndefined),
    status: str = Form(None),
    file: UploadFile = File(PydanticUndefined)
)
```

Upload a batch of annotations by one annotator 


---

<a href="../../../../../../app/routers/annotations.py#L136"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `upload_single_file`

```python
upload_single_file(
    by: str = Form(PydanticUndefined),
    base: str = Form(PydanticUndefined),
    path: str = Form(PydanticUndefined),
    dataset_name: str = Form(PydanticUndefined),
    file: UploadFile = File(PydanticUndefined)
)
```






---

<a href="../../../../../../app/routers/annotations.py#L184"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `save_rrweb_recording`

```python
save_rrweb_recording(data: RrwebRecordingRequest)
```

Save an rrweb session recording as JSON, mirroring the annotation path structure. 


---

<a href="../../../../../../app/routers/annotations.py#L277"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_rrweb_recording`

```python
get_rrweb_recording(label_path: str, dataset_name: str)
```

Retrieve an rrweb session recording JSON. 

Time gaps between separate recording sessions are automatically compressed so that multi-session annotations produce a compact, watchable playback. 


---

<a href="../../../../../../app/routers/annotations.py#L327"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `check_rrweb_recording_exists`

```python
check_rrweb_recording_exists(label_path: str, dataset_name: str)
```

Check if an rrweb recording exists for a given annotation path. 


---

<a href="../../../../../../app/routers/annotations.py#L355"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_annotation`

```python
get_annotation(id: str)
```






---

<a href="../../../../../../app/routers/annotations.py#L365"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_all_annotations_for_dataset`

```python
get_all_annotations_for_dataset(name: str)
```






---

<a href="../../../../../../app/routers/annotations.py#L375"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_case_file`

```python
get_case_file(dataset_name: str, file_path: str)
```






---

<a href="../../../../../../app/routers/annotations.py#L388"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_label_file`

```python
get_label_file(dataset_name: str, label_path: str)
```






---

<a href="../../../../../../app/routers/annotations.py#L408"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `upload_mask`

```python
upload_mask(
    label_path: str = Form(PydanticUndefined),
    dataset_name: str = Form(None),
    status: str = Form(None),
    file: UploadFile = File(PydanticUndefined)
)
```






---

<a href="../../../../../../app/routers/annotations.py#L459"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `download_all_annotations`

```python
download_all_annotations(dataset_name: str = None)
```

Zip the entire annotations directory and return as a downloadable zip. 


---

<a href="../../../../../../app/routers/annotations.py#L492"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_all_annotation_tags`

```python
get_all_annotation_tags(dataset_name: str = None)
```

Return every document in the annotations collection (annotation_path + tags). 


---

<a href="../../../../../../app/routers/annotations.py#L506"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `add_tag_to_annotation`

```python
add_tag_to_annotation(data: TagUpdateRequest)
```

Add a tag to an annotation. Creates the doc if it doesn't exist. 


---

<a href="../../../../../../app/routers/annotations.py#L532"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `remove_tag_from_annotation`

```python
remove_tag_from_annotation(data: TagUpdateRequest)
```

Remove a tag from an annotation. 


---

<a href="../../../../../../app/routers/annotations.py#L551"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `download_annotation`

```python
download_annotation(dataset_name: str, annotation_path: str)
```

Download the .nii.gz file for a specific annotation. 


---

<a href="../../../../../../app/routers/annotations.py#L178"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `RrwebRecordingRequest`





---

#### <kbd>property</kbd> model_extra

Get extra fields set during validation. 



**Returns:**
  A dictionary of extra fields, or `None` if `config.extra` is not set to `"allow"`. 

---

#### <kbd>property</kbd> model_fields_set

Returns the set of fields that have been explicitly set on this model instance. 



**Returns:**
  A set of strings representing the fields that have been set,  i.e. that were not filled from defaults. 






---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
