-[Feedplat](https://github.com/For-W-C/Unified-Web-Browser-Analysis-Tool/wiki/IE-%EC%8B%A0%EB%B2%84%EC%A0%84-%EB%A1%9C%EA%B7%B8-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%BB%AC%EB%9F%BC-%ED%95%B4%EC%84%9D#feedplat)<br>
-[History](https://github.com/For-W-C/Unified-Web-Browser-Analysis-Tool/wiki/IE-%EC%8B%A0%EB%B2%84%EC%A0%84-%EB%A1%9C%EA%B7%B8-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%BB%AC%EB%9F%BC-%ED%95%B4%EC%84%9D#history)<br>
-[iecompat](https://github.com/For-W-C/Unified-Web-Browser-Analysis-Tool/wiki/IE-%EC%8B%A0%EB%B2%84%EC%A0%84-%EB%A1%9C%EA%B7%B8-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%BB%AC%EB%9F%BC-%ED%95%B4%EC%84%9D#iecompat)<br>
-[iecomaptua](https://github.com/For-W-C/Unified-Web-Browser-Analysis-Tool/wiki/IE-%EC%8B%A0%EB%B2%84%EC%A0%84-%EB%A1%9C%EA%B7%B8-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%BB%AC%EB%9F%BC-%ED%95%B4%EC%84%9D#iecompatua)
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>
# Feedplat
**EntryId** 

***

해당 테이블에 속하는 레코드의 엔트리 번호이다. 레코드가 추가될 수록 1씩 증가되며, 테이블을 채운다.

***

<br>

**ContainerId** 

***

레코드가 속하는 테이블의 식별 번호이다.

***

<br>

**CacheId** 

***

-, 모두 0으로 초기화되어 있다.

***

<br>

**UrlHash** 

***

각 URL의 해시 값을 저장한다. 빠른 데이터 검색을 위한 장치로 보인다.

***

<br>

**SecureDirectory** 

***

해당 Feed 데이터가 저장된 폴더의 인덱스 정보

***

<br>

**FileSize** 

***

Feed 데이터의 크기

***

<br>

**Type** 

***

각 데이터의 타입 값을 숫자 형식으로 저장해 놓은 컬럼이다.

***

<br>

**Flags** 

***

-

***

<br>

**AccessCount** 

***

-

***

<br>

**SyncTime** 

***

Feed 데이터 파일의 생성 시간이다. Window 64bit Time 포맷으로 저장된다.(CreationTime == AccessedTime == SyncTime)

***

<br>

**CreationTime** 

***

Feed 데이터 파일의 생성 시간이다. Window 64bit Time 포맷으로 저장된다.(CreationTime == AccessedTime == SyncTime)

***

<br>

**ExpiryTime** 

***

Feed 데이터에서는 사용되지 않는 컬럼이다. 0으로 초기화되어 있다.

***

<br>

**ModifiedTime** 

***

Feed 데이터에서는 사용되지 않는 컬럼이다. 0으로 초기화되어 있다.

***

<br>

**AccessedTime** 

***

Feed 데이터 파일의 생성 시간이다. Window 64bit Time 포맷으로 저장된다.(CreationTime == AccessedTime == SyncTime)

***

<br>

**PostCheckTime** 

***

‘WebCacheV01.dat’에서는 사용되지 않는 컬럼이다. 0으로 초기화되어 있다.

***

<br>

**SyncCount** 

***

-

***

<br>

**ExemptionDelta** 

***

-

***

<br>

**Url** 

***

해당 Feed의 소스 URL 주소를 저장한다.

***

<br>

**Filename** 

***

Feed 데이터 파일명

***

<br>

**FileExtention** 

***

파일 확장자가 저장되는 컬럼으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**RequestHeaders** 

***

해당 데이터의 요청 헤더 값을 저장하는 것으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**ResponseHeaders** 

***

해당 데이터의 응답 헤더 값을 저장한다.

***

<br>

**RedirectUrl** 

***

Referer URL 값을 저장하는 것으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**Group** 

***

Feed 데이터에서는 사용되지 않는 컬럼이다.

***

<br>

**ExtraData** 

***

Feed 데이터에서는 사용되지 않는 컬럼이다.

***

<br><br><br>
# History
**EntryId** 

***

해당 테이블에 속하는 레코드의 엔트리 번호이다. 레코드가 추가될 수록 1씩 증가되며, 테이블을 채운다.

***

<br>

**ContainerId** 

***

레코드가 속하는 테이블의 식별 번호이다.

***

<br>

**CacheId** 

***

-, 모두 0으로 초기화되어 있다.

***

<br>

**UrlHash** 

***

각 URL의 해시 값을 저장한다. 빠른 데이터 검색을 위한 장치로 보인다.

***

<br>

**SecureDirectory** 

***

해당 History 데이터가 저장된 폴더의 인덱스 정보

***

<br>

**FileSize** 

***

History 데이터의 크기

***

<br>

**Type** 

***

각 데이터의 타입 값을 숫자 형식으로 저장해 놓은 컬럼이다.

***

<br>

**Flags** 

***

-

***

<br>

**AccessCount** 

***

해당 History URL에 대한 접근 횟수

***

<br>

**SyncTime** 

***

해당 History URL에 대한 접근 시간이다. Window 64bit Time 포맷으로 저장된다.(AccessedTime == SyncTime)

***

<br>

**CreationTime** 

***

0으로 초기화되어 있다.

***

<br>

**ExpiryTime** 

***

해당 History URL의 만료 시간이다.

***

<br>

**ModifiedTime** 

***

해당 History URL에 대한 마지막 접근 시간 전의 시간 정보이다. Window 64bit Time 포맷으로 저장된다.

***

<br>

**AccessedTime** 

***

해당 History URL에 대한 접근 시간이다. Window 64bit Time 포맷으로 저장된다.(AccessedTime == SyncTime)

***

<br>

**PostCheckTime** 

***

‘WebCacheV01.dat’에서는 사용되지 않는 컬럼이다. 0으로 초기화되어 있다.

***

<br>

**SyncCount** 

***

-

***

<br>

**ExemptionDelta** 

***

-

***

<br>

**Url** 

***

방문한 URL 주소를 저장한다. (http://~ == 사이트 URL, file://~ == 열람한 파일의 로컬 경로, res://~ == XML과 관련된 정보)

***

<br>

**Filename** 

***

History 테이블에서는 사용하지 않는 컬럼이다.

***

<br>

**FileExtention** 

***

파일 확장자가 저장되는 컬럼으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**RequestHeaders** 

***

해당 데이터의 요청 헤더 값을 저장하는 것으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**ResponseHeaders** 

***

해당 데이터의 응답 헤더 값을 저장한다.

***

<br>

**RedirectUrl** 

***

Referer URL 값을 저장하는 것으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**Group** 

***

History 테이블에서는 사용되지 않는 컬럼이다.

***

<br>

**ExtraData** 

***

History 테이블에서는 사용되지 않는 컬럼이다.

***

<br><br><br>
# iecompat
# IECompatCache
**EntryId** 

***

해당 테이블에 속하는 레코드의 엔트리 번호이다. 레코드가 추가될 수록 1씩 증가되며, 테이블을 채운다.

***

<br>

**ContainerId** 

***

레코드가 속하는 테이블의 식별 번호이다.

***

<br>

**CacheId** 

***

-, 모두 0으로 초기화되어 있다.

***

<br>

**UrlHash** 

***

각 URL의 해시 값을 저장한다. 빠른 데이터 검색을 위한 장치로 보인다.

***

<br>

**SecureDirectory** 

***

해당 iecompat 데이터가 저장된 폴더의 인덱스 정보

***

<br>

**FileSize** 

***

iecompat 데이터의 크기

***

<br>

**Type** 

***

각 데이터의 타입 값을 숫자 형식으로 저장해 놓은 컬럼이다.

***

<br>

**Flags** 

***

-

***

<br>

**AccessCount** 

***

해당 iecompat에 대한 접근 횟수

***

<br>

**SyncTime** 

***

해당 iecompat URL에 대한 접근 시간이다. Window 64bit Time 포맷으로 저장된다.(AccessedTime == SyncTime)

***

<br>

**CreationTime** 

***

0으로 초기화되어 있다.

***

<br>

**ExpiryTime** 

***

0으로 초기화되어 있다.

***

<br>

**ModifiedTime** 

***

0으로 초기화되어 있다.

***

<br>

**AccessedTime** 

***

해당 iecompat URL에 대한 접근 시간이다. Window 64bit Time 포맷으로 저장된다.(AccessedTime == SyncTime)

***

<br>

**PostCheckTime** 

***

‘WebCacheV01.dat’에서는 사용되지 않는 컬럼이다. 0으로 초기화되어 있다.

***

<br>

**SyncCount** 

***

-

***

<br>

**ExemptionDelta** 

***

-

***

<br>

**Url** 

***

호환성 보기한 URL 주소를 저장한다.

***

<br>

**Filename** 

***

iecompat 테이블에서는 사용하지 않는 컬럼이다.

***

<br>

**FileExtention** 

***

파일 확장자가 저장되는 컬럼으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**RequestHeaders** 

***

해당 데이터의 요청 헤더 값을 저장하는 것으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**ResponseHeaders** 

***

해당 데이터의 응답 헤더 값을 저장한다.

***

<br>

**RedirectUrl** 

***

Referer URL 값을 저장하는 것으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**Group** 

***

iecompat 테이블에서는 사용되지 않는 컬럼이다.

***

<br>

**ExtraData** 

***

iecompat 테이블에서는 사용되지 않는 컬럼이다.

***

<br><br><br>
# iecompatua
# iecompatuaCache
**EntryId** 

***

해당 테이블에 속하는 레코드의 엔트리 번호이다. 레코드가 추가될 수록 1씩 증가되며, 테이블을 채운다.

***

<br>

**ContainerId** 

***

레코드가 속하는 테이블의 식별 번호이다.

***

<br>

**CacheId** 

***

-, 모두 0으로 초기화되어 있다.

***

<br>

**UrlHash** 

***

각 URL의 해시 값을 저장한다. 빠른 데이터 검색을 위한 장치로 보인다.

***

<br>

**SecureDirectory** 

***

해당 iecompatua 데이터가 저장된 폴더의 인덱스 정보

***

<br>

**FileSize** 

***

iecompatua 데이터의 크기

***

<br>

**Type** 

***

각 데이터의 타입 값을 숫자 형식으로 저장해 놓은 컬럼이다.

***

<br>

**Flags** 

***

-

***

<br>

**AccessCount** 

***

-

***

<br>

**SyncTime** 

***

-

***

<br>

**CreationTime** 

***

-, 0으로 초기화되어 있다.

***

<br>

**ExpiryTime** 

***

-, 0으로 초기화되어 있다.

***

<br>

**ModifiedTime** 

***

-, 0으로 초기화되어 있다.

***

<br>

**AccessedTime** 

***

-

***

<br>

**PostCheckTime** 

***

‘WebCacheV01.dat’에서는 사용되지 않는 컬럼이다. 0으로 초기화되어 있다.

***

<br>

**SyncCount** 

***

-

***

<br>

**ExemptionDelta** 

***

-

***

<br>

**Url** 

***

호환성 보기와 관련된 브라우저를 리스팅한다.

***

<br>

**Filename** 

***

iecompatua 테이블에서는 사용하지 않는 컬럼이다.

***

<br>

**FileExtention** 

***

파일 확장자가 저장되는 컬럼으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**RequestHeaders** 

***

해당 데이터의 요청 헤더 값을 저장하는 것으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**ResponseHeaders** 

***

해당 데이터의 응답 헤더 값을 저장한다.

***

<br>

**RedirectUrl** 

***

Referer URL 값을 저장하는 것으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**Group** 

***

iecompatua 테이블에서는 사용되지 않는 컬럼이다.

***

<br>

**ExtraData** 

***

iecompatua 테이블에서는 사용되지 않는 컬럼이다.

***

<br><br><br>
# Content
**EntryId** 

***

해당 테이블에 속하는 레코드의 엔트리 번호이다. 레코드가 추가될 수록 1씩 증가되며, 테이블을 채운다.

***

<br>

**ContainerId** 

***

레코드가 속하는 테이블의 식별 번호이다.

***

<br>

**CacheId** 

***

-, 모두 0으로 초기화되어 있다.

***

<br>

**UrlHash** 

***

각 URL의 해시 값을 저장한다. 빠른 데이터 검색을 위한 장치로 보인다.

***

<br>

**SecureDirectory** 

***

해당 iecompat 데이터가 저장된 폴더의 인덱스 정보

***

<br>

**FileSize** 

***

iecompat 데이터의 크기

***

<br>

**Type** 

***

각 데이터의 타입 값을 숫자 형식으로 저장해 놓은 컬럼이다.

***

<br>

**Flags** 

***

-

***

<br>

**AccessCount** 

***

해당 iecompat에 대한 접근 횟수

***

<br>

**SyncTime** 

***

해당 iecompat URL에 대한 접근 시간이다. Window 64bit Time 포맷으로 저장된다.(AccessedTime == SyncTime)

***

<br>

**CreationTime** 

***

0으로 초기화되어 있다.

***

<br>

**ExpiryTime** 

***

0으로 초기화되어 있다.

***

<br>

**ModifiedTime** 

***

0으로 초기화되어 있다.

***

<br>

**AccessedTime** 

***

해당 iecompat URL에 대한 접근 시간이다. Window 64bit Time 포맷으로 저장된다.(AccessedTime == SyncTime)

***

<br>

**PostCheckTime** 

***

‘WebCacheV01.dat’에서는 사용되지 않는 컬럼이다. 0으로 초기화되어 있다.

***

<br>

**SyncCount** 

***

-

***

<br>

**ExemptionDelta** 

***

-

***

<br>

**Url** 

***

호환성 보기한 URL 주소를 저장한다.

***

<br>

**Filename** 

***

iecompat 테이블에서는 사용하지 않는 컬럼이다.

***

<br>

**FileExtention** 

***

파일 확장자가 저장되는 컬럼으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**RequestHeaders** 

***

해당 데이터의 요청 헤더 값을 저장하는 것으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**ResponseHeaders** 

***

해당 데이터의 응답 헤더 값을 저장한다.

***

<br>

**RedirectUrl** 

***

Referer URL 값을 저장하는 것으로 보이나, ‘WebCacheV01.dat’에서는 이 컬럼에 저장된 값이 없다.

***

<br>

**Group** 

***

iecompat 테이블에서는 사용되지 않는 컬럼이다.

***

<br>

**ExtraData** 

***

iecompat 테이블에서는 사용되지 않는 컬럼이다.

***
