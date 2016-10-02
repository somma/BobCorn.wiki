# 
## 파일이 수정되는 경우
### 덮어쓰기
* IRP_MJ_CREATE, (Parameters.Create.Options>>24) & FILE_OVERWRITE

### 수정
* IRP_MJ_WRITE

### 삭제
* IRP_MJ_SET_INFORATION, SetFile.FileInformationClass == FileDispositionInformation && ((PFILE_DISPOSITION_INFORMATION)Iopb->Parameters.SetFileInformation.InfoBuffer)->DeleteFile == TRUE
* IRP_MJ_CREATE, Parameters.Create.Options & FILE_DELETE_ON_CLOSE


# 
