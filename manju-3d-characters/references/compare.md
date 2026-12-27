# 大批角色的可选复核

按 [身份判据](identity.md) 合并实际身体后，每个同性别组逐对计算。群像成员也要参加。无工具时手工逐对完成。另查跨组易混者。输入只用本剧已核实、在本次画幅可见的中大尺度特征，不向用户索要填表。不得拿名字、身份标签、细小色差、表情、伤妆或皮肤瑕疵当特征。

每条记录由唯一主体代号与属性字典组成。属性键是已归一、互相独立的一种可见特征，同一事实的不同写法先合并。值是“形状或主色等归一描述、来源定位”二元组。缺项、未见、不可见均省去。锁定的主体对单独传入。仅用函数筛查，不把文字比较当成最终视觉判定。

```python
from itertools import combinations

def review_group(rows, locked=()):
    rows = list(rows)
    if len({person for person, _ in rows}) != len(rows):
        raise ValueError("先合并同一身体的别名和变体")
    exceptions = {frozenset(pair) for pair in locked}
    result = []
    for (a, left), (b, right) in combinations(rows, 2):
        evidence = []
        for key in sorted(left.keys() & right.keys()):
            lv, ls = left[key]
            rv, rs = right[key]
            if all((lv, ls, rv, rs)) and lv != rv:
                evidence.append((key, lv, ls, rv, rs))
        if frozenset((a, b)) in exceptions:
            status = "剧情锁定"
        elif len(evidence) < 2:
            status = "证据不足"
        else:
            status = "待核实独立性与可见性"
        result.append((a, b, evidence, status))
    return result
```

核对应有 n×(n−1)/2 对。逐项回到原文或定稿验证，排除不在同一时点、同义、重复计数或只有微小区别的条目。剩下至少两项才通过。换装后重新用当前可见项核对。不得以全量覆盖冒充全部通过。
