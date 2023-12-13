# Azure 앱 Service 웹앱에 Docker 컨테이너 배포

# 연습1 - 작업1 - 9번

![image](https://github.com/MicrosoftLearningKorea/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions.ko-kr/assets/24690076/402f739b-7350-4d8d-972d-5e4da6884b1e)


# 연습2 - 작업1 - 7번
* permission요구가 있으면 (2번째,3번째 그림) permit한다.   

![image](https://github.com/MicrosoftLearningKorea/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions.ko-kr/assets/24690076/f731c592-533f-42f1-9931-aa5cfcb78ba0)

![image](https://github.com/MicrosoftLearningKorea/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions.ko-kr/assets/24690076/89603e9c-d7e8-42e9-ab6f-ad59d9456385)

![image](https://github.com/MicrosoftLearningKorea/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions.ko-kr/assets/24690076/ca272970-d958-497d-ae84-13e8259484f8)


# 연습2 - 작업2 - 7번
* CI와 마찬가지로 permission요구가 있으면 (2번째,3번째 그림) permit한다.   

![image](https://github.com/MicrosoftLearningKorea/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions.ko-kr/assets/24690076/be58849c-4385-4c99-a68f-b70ebe4a708d)

![image](https://github.com/MicrosoftLearningKorea/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions.ko-kr/assets/24690076/89603e9c-d7e8-42e9-ab6f-ad59d9456385)

![image](https://github.com/MicrosoftLearningKorea/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions.ko-kr/assets/24690076/ca272970-d958-497d-ae84-13e8259484f8)


# 연습3 - 작업1 - 4번,5번
* scope 관련 애러가 남, 아래 구문을 바꾸어서 실행할것.  
* ACR이름을 생성된 이름으로 수정할것.

> spId=$(az ad sp list --display-name sp-az400-azdo --query "[].id" --output tsv)   
> echo $spId   
> roleName=$(az role definition list --name "User Access Administrator" --query "[0].name" --output tsv)   
> echo $roleName   
> acrId=$(az acr show --name cr6bz2buhdoj2ea --query id --output tsv)   
> echo $acrId   

> az role assignment create --assignee $spId --role $roleName --scope $acrId   




