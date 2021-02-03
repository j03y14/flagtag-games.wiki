### package.json의 dependency와 dev-dependency

dotenv를 리액트에서 사용하려다보니 require('dotenv') 부분에서 린트에러가 발생하였다.
이를 해결하기 위한 방법으로 dotenv-webpack을 사용하게 됐는데, 두개 모두 인스톨을 하고 보니 dotenv는 dependencies에 있고, dotenv-webpack은 devDependencues에 있어서 의문을 가지게 되었다.

package.json 파일에는 해당 어플리케이션이 의존하는 패키지들의 리스트가 올라간다. 이때, 패키지의 리스트들을 semantic하게 정리하는데. 이 과정에서 dependencies와 devDependencies가 생긴다.
- "dependencies": 프로덕션 단계에서 사용되는 패키지
- "devDependencies": 로컬의 개발이나 테스팅 단계에서 사용되는 패키지

바벨이나 웹팩 패키지들은 트랜스파일링이나 번들링단계에서 동작을 마치고, 배포이후에는 동작할 필요가 없기 때문에 devDependencies가 된다.

처음의 문제로 돌아가서, dotenv-webpack은 환경변수를 리액트 앱 어디서나 불러올 수 있도록 번들링 단계에서 동작하기 때문에 devDependencies에 포함되는것으로 보인다. 

https://docs.npmjs.com/specifying-dependencies-and-devdependencies-in-a-package-json-file