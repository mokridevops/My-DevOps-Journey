
Docker image scan:
==================

Base OS must be scanned and image must also me scanned, as it might also have vulnerabilities

<img width="1304" height="933" alt="image" src="https://github.com/user-attachments/assets/0e787199-e3dc-4538-b7c8-985a0bd5a4cd" />


Trivy:
=======
<img width="1868" height="938" alt="image" src="https://github.com/user-attachments/assets/42902b5a-b825-4b65-ac87-f9768ea97d8f" />


<img width="827" height="156" alt="image" src="https://github.com/user-attachments/assets/1b02a441-08cd-4d3c-84a9-eee7ded2849d" />

<img width="1701" height="62" alt="image" src="https://github.com/user-attachments/assets/94d476db-767b-449a-bffe-48849a128f68" />

<img width="1731" height="532" alt="image" src="https://github.com/user-attachments/assets/1548ea76-a866-4415-87b7-f1701bb815be" />

 <img width="1630" height="815" alt="image" src="https://github.com/user-attachments/assets/885576c6-91f1-40ce-8611-68681c258a6b" />

 <img width="1666" height="430" alt="image" src="https://github.com/user-attachments/assets/5550d97a-05cd-4dde-a031-11e51102165b" />

<img width="1391" height="67" alt="image" src="https://github.com/user-attachments/assets/00af0fea-39f0-48ae-8f29-3d236cb089b6" />


<img width="1666" height="791" alt="image" src="https://github.com/user-attachments/assets/f23a6ac8-304d-4417-b4a5-75daa23d1b14" />

<img width="1664" height="874" alt="image" src="https://github.com/user-attachments/assets/1e2312ce-9f93-4e73-b51e-761429eea196" />

<img width="1681" height="807" alt="image" src="https://github.com/user-attachments/assets/79f049ff-ebaa-44ce-a6a2-410197c68503" />

exit-code is 1 - then pipeline will fail

<img width="1674" height="604" alt="image" src="https://github.com/user-attachments/assets/3e94aa19-62ae-453b-839f-d4feff5d7de1" />

no issues in docker file

<img width="1451" height="888" alt="image" src="https://github.com/user-attachments/assets/bf50071f-7d79-4c08-8aa9-2b77452081e5" />


<img width="1907" height="949" alt="image" src="https://github.com/user-attachments/assets/09e1c79f-9144-40c4-b036-bfec2f7367a2" />

present issues are there in baseOS


lets write the pipeline:

We write it after Docker image is build:

<img width="1888" height="967" alt="image" src="https://github.com/user-attachments/assets/1c81240d-f2fe-4e38-be0c-f0b2000a3ef8" />


<img width="1912" height="965" alt="image" src="https://github.com/user-attachments/assets/b82435c9-a1bc-423a-bfad-8dda1ebf3ea4" />


lets create a new build:

<img width="1906" height="1003" alt="image" src="https://github.com/user-attachments/assets/babe6bd5-d8b0-49dc-a82d-a1195fb635b3" />


<img width="1902" height="958" alt="image" src="https://github.com/user-attachments/assets/0a449ee8-bee0-4dd4-8743-26f17a2ab1fe" />

lets do ECR image push after the scan is successful

<img width="1902" height="958" alt="image" src="https://github.com/user-attachments/assets/0bcf2802-c7c7-46fb-9d5e-4d1554f39658" />



<img width="1905" height="998" alt="image" src="https://github.com/user-attachments/assets/7c94fa2f-ee8b-4d06-8423-6487b742d7f2" />


<img width="1893" height="956" alt="image" src="https://github.com/user-attachments/assets/eee0585f-8689-4196-9863-55a8264d5bf8" />

<img width="1873" height="952" alt="image" src="https://github.com/user-attachments/assets/f8fd6851-6892-4057-b4d1-b86206ec96f1" />


we didn't install these packages in the OS: libcrypto3, libssl3

so, what we can do is to update to next version of the OS

lets go to dockerhub and find out if there is any next version:

<img width="1857" height="931" alt="image" src="https://github.com/user-attachments/assets/b81796ff-2f12-44c3-b321-68dc0d1600f2" />



we have 3.22 and 3.23, we are using 3.22 currently, lets try to use 3.23



<img width="1406" height="920" alt="image" src="https://github.com/user-attachments/assets/3939dcec-c271-4552-b50f-bb89319ed372" />



<img width="1906" height="945" alt="image" src="https://github.com/user-attachments/assets/33d0f92a-9dcd-4d08-88d9-1a41fde4bf02" />




for 3.23 also we go these two issues
<img width="1871" height="867" alt="image" src="https://github.com/user-attachments/assets/2be40601-2be0-48bc-bc83-4c52d97420b3" />

then lets do:

apk update && apk upgrade --no-cache && \

<img width="1073" height="679" alt="image" src="https://github.com/user-attachments/assets/c496edb3-8c4b-4cd4-9083-8bd8f76e0270" />

<img width="1875" height="896" alt="image" src="https://github.com/user-attachments/assets/49471b42-1b9f-4687-91ca-38a12620cb10" />

<img width="1635" height="869" alt="image" src="https://github.com/user-attachments/assets/c605576f-0a96-42d3-9bd2-4161169a3751" />




Jenkins Shared Library:
=======================

<img width="882" height="422" alt="image" src="https://github.com/user-attachments/assets/1716e3ee-c5da-4a00-8849-bf915a90ca6b" />

 <img width="1678" height="525" alt="image" src="https://github.com/user-attachments/assets/2bcf83d3-ee06-4820-91e1-ac94533a09fe" />


 <img width="1024" height="614" alt="image" src="https://github.com/user-attachments/assets/4bcfee3c-9128-4939-83e2-ee3c999300d7" />

 <img width="1726" height="1001" alt="image" src="https://github.com/user-attachments/assets/e8ec0f3b-4bd3-4683-aa6b-c8ec90402d14" />

 
<img width="1726" height="1001" alt="image" src="https://github.com/user-attachments/assets/a3d2654f-50ca-40a4-a6e0-7c708a749f2a" />

<img width="1347" height="888" alt="image" src="https://github.com/user-attachments/assets/f3a1c3b8-078d-4afc-9375-5076af5d2cac" />

now, if i want to write the pipeline for nodejs for eks deployment?

nodejsEKSPipeline.groovy

<img width="1795" height="957" alt="image" src="https://github.com/user-attachments/assets/62c07750-d358-4b7a-81cb-b6643c72f41c" />

If we want to write pipelines for any branch - we should construct - multibranch pipeline

<img width="1558" height="943" alt="image" src="https://github.com/user-attachments/assets/f8aee7af-ae2c-4992-970b-be90085e79fe" />


when we select Multibranch pipeline, Jenkins will scan all the branches

<img width="1054" height="884" alt="image" src="https://github.com/user-attachments/assets/276af5b8-7669-4e09-ac20-0427c98e0d8b" />

<img width="1745" height="949" alt="image" src="https://github.com/user-attachments/assets/d895d95c-b732-451f-ac30-1606d53b19b3" />

<img width="1745" height="949" alt="image" src="https://github.com/user-attachments/assets/9881d5b1-05f1-4314-828d-0caac9465a2a" />

<img width="1332" height="969" alt="image" src="https://github.com/user-attachments/assets/f98127a8-d21e-4f0f-b778-fb831e684956" />

<img width="1876" height="946" alt="image" src="https://github.com/user-attachments/assets/74228167-89db-45c1-9e9f-e95922236b7b" />

we only have main branch as of now

<img width="1256" height="841" alt="image" src="https://github.com/user-attachments/assets/ab49c6a3-20d8-4f56-ab6f-214ae942c264" />


<img width="1376" height="814" alt="image" src="https://github.com/user-attachments/assets/3b58b21a-d24a-4c54-873c-16620cc16f58" />

<img width="1100" height="124" alt="image" src="https://github.com/user-attachments/assets/85f9eb5d-e301-4e66-9dd4-3eb31ce83ab2" />

<img width="1016" height="270" alt="image" src="https://github.com/user-attachments/assets/43f95115-b48b-4ce8-882d-fb461b04c8af" />


<img width="1325" height="582" alt="image" src="https://github.com/user-attachments/assets/0d4e3764-acf2-4425-b512-9e8ebc8ee58a" />

<img width="1183" height="329" alt="image" src="https://github.com/user-attachments/assets/55f0a792-36d0-419b-90c2-c53497ae4e44" />

<img width="1367" height="202" alt="image" src="https://github.com/user-attachments/assets/844ec7f3-5e79-4d88-b989-813268b9d7bf" />



<img width="1679" height="974" alt="image" src="https://github.com/user-attachments/assets/498603c5-29ac-446d-9635-7bdbc95eb9bd" />


we have lot of environment variables in Jenkins, we can use them, lets try to print all the environment variables in jenkins

<img width="1615" height="940" alt="image" src="https://github.com/user-attachments/assets/c3f2fcef-43df-47e4-aa0c-be14b7f8d92b" />



<img width="1483" height="951" alt="image" src="https://github.com/user-attachments/assets/10fd5bf6-e2f7-4a31-8770-82b3d45b2867" />



<img width="1555" height="971" alt="image" src="https://github.com/user-attachments/assets/bc57b49f-e681-47bf-873c-7099c87f9e1d" />

all these are jenkins environment variables

<img width="1875" height="964" alt="image" src="https://github.com/user-attachments/assets/e79cbad8-e750-4053-8144-27f3ef7a702d" />


<img width="1428" height="922" alt="image" src="https://github.com/user-attachments/assets/277698f3-4b55-424c-bd71-75b208357691" />

<img width="1864" height="991" alt="image" src="https://github.com/user-attachments/assets/611835bf-988d-41cd-955c-b28d1758f416" />

<img width="1624" height="944" alt="image" src="https://github.com/user-attachments/assets/cd3386fe-a027-43e2-8dc1-2096abec032b" />

<img width="1859" height="858" alt="image" src="https://github.com/user-attachments/assets/21a3358d-e8d8-4d19-bcca-63dd9a624274" />
<img width="1047" height="681" alt="image" src="https://github.com/user-attachments/assets/cd4d1145-170b-495b-acb2-9d5cdd3b58cd" />

<img width="1886" height="878" alt="image" src="https://github.com/user-attachments/assets/d1192c4e-8b51-4915-b5df-9c821aefdaa0" />

<img width="1901" height="937" alt="image" src="https://github.com/user-attachments/assets/23b92a04-0bbc-40ec-915a-05d7f404f38b" />

<img width="1313" height="785" alt="image" src="https://github.com/user-attachments/assets/f4356e14-3535-46fd-a42c-f10e4c8d57cc" />


<img width="1800" height="857" alt="image" src="https://github.com/user-attachments/assets/5ff9d134-9006-43ba-8334-60640f300a92" />

<img width="1890" height="842" alt="image" src="https://github.com/user-attachments/assets/737c504f-ace8-4f01-94d4-7b18f1e07d3f" />








