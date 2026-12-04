---
title: app.services.chunked_upload
---

<!-- markdownlint-disable -->

<a href="../../../../../../app/services/chunked_upload.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `app.services.chunked_upload`




**Global Variables**
---------------
- **DEFAULT_CHUNK_SIZE**
- **STALE_SESSION_SECONDS**
- **STREAM_BUFFER_SIZE**

---

<a href="../../../../../../app/services/chunked_upload.py#L71"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `cleanup_stale_sessions`

```python
cleanup_stale_sessions() → None
```






---

<a href="../../../../../../app/services/chunked_upload.py#L93"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `init_upload`

```python
init_upload(
    dataset_name: str,
    filename: str,
    total_size: int,
    total_chunks: int
) → dict
```






---

<a href="../../../../../../app/services/chunked_upload.py#L127"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `save_chunk`

```python
save_chunk(
    dataset_name: str,
    upload_id: str,
    chunk_index: int,
    file_obj: IO[bytes]
) → dict
```






---

<a href="../../../../../../app/services/chunked_upload.py#L160"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `prepare_complete_upload`

```python
prepare_complete_upload(dataset_name: str, upload_id: str) → tuple[dict, bool]
```

Validate all chunks are present and mark session as processing. 

Returns (response_dict, should_start_worker). 


---

<a href="../../../../../../app/services/chunked_upload.py#L189"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `assemble_and_extract`

```python
assemble_and_extract(dataset_name: str, upload_id: str) → None
```






---

<a href="../../../../../../app/services/chunked_upload.py#L219"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_upload_status`

```python
get_upload_status(dataset_name: str, upload_id: str) → dict
```






---

<a href="../../../../../../app/services/chunked_upload.py#L242"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `abort_upload`

```python
abort_upload(dataset_name: str, upload_id: str) → None
```






---

<a href="../../../../../../app/services/chunked_upload.py#L16"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `UploadNotFoundError`








---

<a href="../../../../../../app/services/chunked_upload.py#L20"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `UploadValidationError`










---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
