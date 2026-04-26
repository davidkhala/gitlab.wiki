# for pypi

History
- Released in 2020‑03, as part of GitLab 12.10 release

## case: uv 只从 GitLab 拉包（不 fallback 到 PyPI）
```
[tool.uv.index]
url = "https://<username>:<token>@gitlab.example.com/api/v4/projects/<project_id>/packages/pypi/simple"
no_index = true
```

## case 2: GitLab + PyPI 共存
```
[tool.uv.index]
url = "https://pypi.org/simple"

[[tool.uv.index.extra]]
url = "https://<username>:<token>@gitlab.example.com/api/v4/projects/<project_id>/packages/pypi/simple"
```
## publish
GitLab 只支持 Twine 上传，不支持 PEP 691/PEP 694 的 upload API
```
python -m twine upload --repository-url https://gitlab.example.com/api/v4/projects/<project_id>/packages/pypi dist/*

```

