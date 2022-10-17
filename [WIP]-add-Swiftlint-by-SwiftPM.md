## 暫定対応 (Cocoa pods)
- podでSwiftLintの追加
- ビルド時のスクリプトを追加
```shell
if which "${PODS_ROOT}/SwiftLint/swiftlint" >/dev/null; then
    ${PODS_ROOT}/SwiftLint/swiftlint
else
    echo "warning: SwiftLint not installed, download from https://github.com/realm/SwiftLint"
fi
```
- この対応が必要かも
  - [Xcode14（Version 14.0 beta）で作ったプロジェクトがpod initできない](https://qiita.com/MaskerDog/items/37b21946edc6acedc518)

---

## Procedure


## Reference
- https://scrapbox.io/tasuwo-ios/SPM%E7%B5%8C%E7%94%B1%E3%81%A7SwiftLint%E3%82%84SwiftFormat%E3%82%92%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B
- https://zenn.dev/kyome/articles/c9e812ed7a11e8