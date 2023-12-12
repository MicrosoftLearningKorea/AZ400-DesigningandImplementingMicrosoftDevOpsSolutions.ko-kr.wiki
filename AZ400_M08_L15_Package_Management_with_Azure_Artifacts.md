# Azure Artifacts로 패키지 관리

# 연습1 - 작업2 - 1번

![image](https://github.com/MicrosoftLearningKorea/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions.ko-kr/assets/24690076/78abb2c8-cc48-44c2-9d89-6c8aae6c58c5)

![image](https://github.com/MicrosoftLearningKorea/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions.ko-kr/assets/24690076/ebc8e9b1-165f-405b-b2e3-e4314ab55f03)



# 연습1 - 작업2 - 16번
* .\nuget.exe pack ./EShopOnWeb.Shared.csproj   
* 대신에 아래 구문 쓸 것.   
* dotnet pack ./EShopOnWeb.Shared.csproj    



# 연습1 - 작업3 - 1번
* 아래와 같은 오류가 난다면, "-ExcludeVersion"를 제외하고 실행할 것.
> .\nuget install HelloWorld -ExcludeVersion  
> .\nuget install HelloWorld    <-- 이렇게 실행   

![image](https://github.com/MicrosoftLearningKorea/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions.ko-kr/assets/24690076/f846d97f-6487-4b4d-b55b-487c36bb4286)   

![image](https://github.com/MicrosoftLearningKorea/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions.ko-kr/assets/24690076/b736bab0-089e-44c3-9a39-bad0ad2be02f)


# 연습1 - 작업4 - 1번
* 버전까지 꼭 찝어서 경로를 잘 확인하고 실행할것.

![image](https://github.com/MicrosoftLearningKorea/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions.ko-kr/assets/24690076/2689e37c-8321-49b4-8a8a-376083ebbc3b)