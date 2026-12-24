# 이도훈 기술 블로그

https://doveloper17.github.io/blog/

[Jekyll](https://jekyllrb.com)과 [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 테마로 만든 블로그입니다. `main` 브랜치에 push하면 GitHub Actions가 빌드해서 배포합니다.

## 로컬에서 보기

Ruby 3.1 이상이 필요합니다.

```bash
bundle install
bundle exec jekyll serve --drafts
```

http://localhost:4000/blog/ 에서 볼 수 있습니다. 초안은 `_drafts`에 두며 저장소에는 올라가지 않습니다.
