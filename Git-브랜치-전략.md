## Git 브랜치 전략

<div markdown="1">
    <a href="https://techblog.woowahan.com/2553/">참고) 우아한 형제들 기술 블로그 - 우린 Git-flow를 사용하고 있어요</a>
    <p>
    <ul>
        <li><code>main</code> : 배포시 사용하는 브랜치</li>
        <li><code>develop</code> : 다음 출시 버전을 개발하는 브랜치<ul>
                <li>다음 릴리즈를 위해 언제든 배포될 수 있는 상태</li>
                <li>하나의 기능 구현이 끝나면, develop 브랜치로 병합할 것</li>
            </ul>
        </li>
        <li><code>feature</code> : 기능을 개발하는 브랜치<ul>
                <li>기능을 완성할 때 까지 유지하며, 완성시 <code>develop</code>브랜치로 merge</li>
                <li><code>feature</code>는 이슈번호를 기준으로 생성</li>
                <li>Ex) <code>feature-2/example</code></li>
            </ul>
        </li>
        <li><code>release</code> : 릴리즈를 준비하는 브랜치(QA)</li>
        <li><code>hotfix</code> : 배포 버전에서 생긴 문제로 긴급한 트러블 슈팅이 필요할 때 개발이 진행되는 브랜치</li>
    </ul>
    <p align="center">
        <img src="https://user-images.githubusercontent.com/46064193/124911385-a74b2c00-e027-11eb-982d-a96e6c40d5b3.png" alt="Branch Strategy" width="500">
    </p>
</div>