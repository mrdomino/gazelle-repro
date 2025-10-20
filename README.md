In this repository, the following fails:
```sh
bazel run @com_github_sqlc_dev_sqlc//cmd/sqlc
```

However, the following (which ignores the incorrect BUILD files Gazelle has generated for github.com/pingcap/tidb) succeeds:
```sh
bazel run //:go -- tool sqlc
```
