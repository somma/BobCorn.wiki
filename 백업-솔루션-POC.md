# 구현 방안
## 파일이 수정되는 경우
### 덮어쓰기
* IRP_MJ_CREATE, (Parameters.Create.Options>>24) & FILE_OVERWRITE
* IRP_MJ_SET_INFORMATION, SetFile.FileInformationClass == FileRenameInformation && ((PFILE_RENAME_INFORMATION)Iopb->Parameters.SetFileInformation.InfoBuffer)->ReplaceIfExists == TRUE

### 수정
* IRP_MJ_WRITE
* IRP_MJ_ACQUIRE_FOR_SECTION_SYNCHRONIZATION, Iopb->Parameters.AcquireForSectionSynchronization.PageProtection & PAGE_READWRIT

### 삭제
* IRP_MJ_SET_INFORATION, SetFile.FileInformationClass == FileDispositionInformation && ((PFILE_DISPOSITION_INFORMATION)Iopb->Parameters.SetFileInformation.InfoBuffer)->DeleteFile == TRUE
* IRP_MJ_CREATE, Parameters.Create.Options & FILE_DELETE_ON_CLOSE


## 백업 시점별 방법
### 공통
* IRP를 처리한 이후에는 이미 파일이 훼손된 상태이므로 Pre에서 백업을 수행하여야 한다.
* Pre 단계에서 현재 IRP가 발생한 파일에 대하여 유저모드의 fclose를 수행할 경우 데드락 발생 
(IRP_MJ_CLEANUP까지 정상 실행되나 fclose가 반환을 하지 않음.)
* Paging 파일과 같은 Memory Backup File에 대한 예외 처리를 할 것

### IRP_MJ_CREATE
* FileObject가 생성되기 전이므로 파일을 직접 로드하여 처리하여야 한다.

### IRP_MJ_SET_INFORMATION
* delete : FileObject가 이미 생성된 이후이므로 FltReadFile 등을 사용하여 데이터를 백업한다.
* rename : 충돌하는 파일의 FileObject를 얻을 수 없으므로 파일을 직접 로드하여 처리하여야 한다.

### IRP_MJ_WRITE
* FileObject가 이미 생성된 이후이므로 FltReadFile 등을 사용하여 데이터를 백업한다.

### IRP_MJ_ACQUIRE_FOR_SECTION_SYNCHRONIZATION
* FileObject가 이미 생성된 이후이므로 FltReadFile 등을 사용하여 데이터를 백업한다.


## 백업 대상 판별 방법
### 공통
* 해당 확장자의 기본 연결 프로그램 설정 사용
* 알려진 시스템 임시 파일 제외 (pagefile.sys, prefetch 파일 등)
* FltQueryInformationFile의 FileHardLinkInformation 옵션을 이용한 Hard Link의 확장자 확인

### 이미지
* 알려진 확장자 기반 필터링

### 문서
* 알려진 확장자 기반 필터링

### DB, Log 파일
* 알려진 확장자 기반 필터링


## 주요 프로그램의 파일 수정 방식

### notepad
* 파일 저장시에는 IRP_MJ_WRITE

### wordpad
* 확장자에 따라서 다르게 동작
* doc은 IRP_MJ_CREATE에서 file_overwrite 옵션을 사용
* docx는 임시 파일에 write 후 I/O가 완료되면 기존 파일의 이름을 바꾼 뒤 삭제하고 임시 파일의 이름을 변경함.

### 한글
* 파일 저장시에는 IRP_MJ_WRITE

### explorer
* 파일 복사 붙여넣기시 이름이 겹칠 경우  IRP_MJ_CREATE에서 file_overwrite 옵션을 사용하여 덮어쓰기를 수행
* 파일 이동시 이름이 겹칠 경우 IRP_MJ_SET_INFORMATION에서 rename에 replace 옵션을 사용

### mspaint
* 임시 파일에 write 후 I/O가 완료되면 rename을 사용하여 기존 파일에 덮어쓰기를 수행

#

## 주요 파일 보호 방법
### 경로 접근 차단
* IoQueryFileDosDeviceName를 이용하여 path를 Dos Name으로 단일화하여 차단
* FltGetFileNameInformation의 FLT_FILE_NAME_NORMALIZED 옵션을 이용한 경로 표준화 (검토 필요)
### 파일 접근 차단
* ACL 수정을 통한 유저 계정의 직접적인 접근 차단

# 기타 사항

## 진행 상황
ToDo : 
* FltGetFileNameInformation 기능 확인
* Memory mapped file I/O case 추가 분석

진행 중 :
* Case : Rename을 통한 Replace


## 참고 자료

### https://projects.honeynet.org/capture-hpc
* 악성코드 행위 로깅 시스템 (8년전에 종료된 것으로 추정)
* Minifilter를 이용하여 삭제된 파일을 백업함 => 결함 : write 발생시에 백업하지 않음. 내용을 지운 후 삭제시 우회 가능

