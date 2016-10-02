# 
## 파일이 수정되는 경우
### 덮어쓰기
* IRP_MJ_CREATE, (Parameters.Create.Options>>24) & FILE_OVERWRITE

### 수정
* IRP_MJ_WRITE

### 삭제
* IRP_MJ_SET_INFORATION, SetFile.FileInformationClass == FileDispositionInformation && ((PFILE_DISPOSITION_INFORMATION)Iopb->Parameters.SetFileInformation.InfoBuffer)->DeleteFile == TRUE
* IRP_MJ_CREATE, Parameters.Create.Options & FILE_DELETE_ON_CLOSE

## 백업 방법
### 공통
* IRP를 처리한 이후에는 이미 파일이 훼손된 상태이므로 Pre에서 백업을 수행하여야 한다.
* Pre 단계에서 현재 IRP가 발생한 파일에 대하여 유저모드의 fclose를 수행할 경우 데드락 발생 
(IRP_MJ_CLEANUP까지 정상 실행되나 fclose가 반환을 하지 않음.)

### IRP_MJ_CREATE
* FileObject가 생성되기 전이므로 파일을 직접 로드하여 분석하여야 한다.

### IRP_MJ_SET_INFORMATION
* FileObject가 이미 생성된 이후이므로 FltReadFile 등을 사용하여 데이터를 백업한다.
* 멀티코어 환경에서 I/O가 여러번 일어날 경우 Error가 반환하므로 Async를 이용한다. => 처리 순서 확인 필요

### IRP_MJ_WRITE
* FileObject가 이미 생성된 이후이므로 FltReadFile 등을 사용하여 데이터를 백업한다.
* 멀티코어 환경에서 I/O가 여러번 일어날 경우 Error가 반환하므로 Async를 이용한다. => 처리 순서 확인 필요


