# 增强的影响王朝兴衰决议

新增了一个决议，1 次相当于触发 10 次原有的“影响王朝兴衰”决议，

## 使用方法

“决议“ - ”王朝兴衰决议“组 - ”增强的影响王朝兴衰“

## 兼容性

不涉及任何文件覆盖，不存在兼容性问题。

## Q&A

### AI 会使用吗？

不会

如有问题，烦请反馈。

# Enhanced Shape the Dynastic Cycle decision

Adds a new decision that triggers the equivalent of 10 instances of the original "Shape the Dynastic Cycle" decision in one action.

## Usage

"Decisions" - "Dynastic Cycle Decisions" group - "Enhanced Shape the Dynastic Cycle"

## Compatibility

No file overwrites are involved, ensuring full compatibility with other mods.

## Crash

Should not be an issue with this mod.

There was a save file that crashed when accidentally opening `DynasticCycleWindow`. Analysis of exception.txt revealed a null pointer exception during `ParticipantsData` sorting process, which should not be an issue with this mod.

Principle: Just wraps a loop around the original decision and removes AI tendency related code.

```
while = {
    count = 10
    trigger_situation_catalyst = catalyst_movement_consulted_heaven_advancement_negative
}
```

If you encounter any issues, please provide feedback.

---

# 強化された王朝の循環を導く

新しい決議を追加し、1回で元の「王朝の循環を導く」決議の10回分に相当する効果を発動します。

## 使用方法

「決断」 - 「王朝の循環の決断」グループ - 「強化された王朝の循環を導く」

## 互換性

ファイルの上書きはなく、他のMODとの互換性に問題はありません。

## クラッシュ

本MODの問題ではないはずです。

あるセーブデータで、`DynasticCycleWindow`を誤って開いたときにクラッシュが発生しました。exception.txtの分析により、`ParticipantsData`のソート処理中にヌルポインタ例外が発生していることが判明しましたが、これは本MODの問題ではないはずです。

原理：元の決議の上にループを追加し、AI傾向に関するコードを削除しました。

```
while = {
    count = 10
    trigger_situation_catalyst = catalyst_movement_consulted_heaven_advancement_negative
}
```

問題が発生した場合は、フィードバックをお願いします。

---

# 강화된 왕조 주기 형성

새로운 결의를 추가하며, 1회로 기존 "왕조 주기 형성" 결의의 10회에 해당하는 효과를 발동합니다.

## 사용 방법

"결단" - "왕조 주기 결단" 그룹 - "강화된 왕조 주기 형성"

## 호환성

파일 덮어쓰기가 없어 다른 모드와의 호환성 문제가 없습니다.

## 충돌

본 모드의 문제가 아닌 것으로 보입니다.

어떤 저장 파일에서 `DynasticCycleWindow`를 실수로 열었을 때 충돌이 발생했습니다. exception.txt 분석 결과 `ParticipantsData` 정렬 과정에서 널 포인터 예외가 발생하는 것으로 확인되었으나, 이는 본 모드의 문제가 아닌 것으로 보입니다.

원리: 기존 결의 위에 루프를 추가하고 AI 경향 관련 코드를 삭제했습니다.

```
while = {
    count = 10
    trigger_situation_catalyst = catalyst_movement_consulted_heaven_advancement_negative
}
```

문제가 발생하면 피드백을 제공해 주세요.
