---
type: source
title: 十大经典排序算法总结
authors: [Guide]
year: 2026
url: "https://javaguide.cn/cs-basics/algorithms/10-classical-sorting-algorithms.html"
venue: JavaGuide
created: 2026-09-07
updated: 2026-09-07
tags: [算法, 排序, Java, JavaGuide, 计算机基础]
related: [排序算法, 比较排序与非比较排序, 十种排序算法复杂度对比, 基数排序-计数排序-桶排序, 基数排序实现与文字描述一致性, 面试复盘表是否遗漏希尔排序]
sources: ["十大经典排序算法总结-JavaGuide.html"]
---
# 十大经典排序算法总结

## 来源信息

本文是 JavaGuide 在「计算机基础」栏目发布的排序算法总结，作者标注为 Guide。文章 URL 为：

<https://javaguide.cn/cs-basics/algorithms/10-classical-sorting-algorithms.html>

页面元数据声明文章标题为「十大经典排序算法总结」，标签为「算法」，修改时间为 `2026-07-21T09:00:04.000Z`。原始发布日期尚未从来源中确认，因此本页的 `year: 2026` 仅依据可确认的修改年份，不应视为首次发布日期。

页面由 `VuePress 2.0.0-rc.28` 与 `VuePress Theme Hope 2.0.0-rc.106` 生成，正文约 8138 字，预计阅读时间约 27 分钟。

## 内容范围

文章只讨论内部排序算法，使用 Java 给出十种经典排序算法的原理、步骤、代码实现和复杂度分析：

- 比较类排序：[[冒泡排序]]、[[选择排序]]、[[插入排序]]、[[希尔排序]]、[[归并排序]]、[[快速排序]]、[[堆排序]]
- 非比较类排序：[[计数排序]]、[[桶排序]]、[[基数排序]]

文章从时间复杂度、空间复杂度、稳定性和是否原地排序等维度进行比较，并说明内部排序与外部排序并不是算法固有的分类标签：同一算法可以设计出适用于内存或外部存储的不同实现。

## 十种算法对比

| 排序算法 | 时间复杂度（平均） | 时间复杂度（最差） | 时间复杂度（最好） | 空间复杂度 | 是否原地 | 稳定性 |
|---|---|---|---|---|---|---|
| 冒泡排序 | `O(n^2)` | `O(n^2)` | `O(n)` | `O(1)` | 是 | 稳定 |
| 选择排序 | `O(n^2)` | `O(n^2)` | `O(n^2)` | `O(1)` | 是 | 不稳定 |
| 插入排序 | `O(n^2)` | `O(n^2)` | `O(n)` | `O(1)` | 是 | 稳定 |
| 希尔排序 | 取决于增量序列 | `O(n^2)` | `O(nlogn)` | `O(1)` | 是 | 不稳定 |
| 归并排序 | `O(nlogn)` | `O(nlogn)` | `O(nlogn)` | `O(n)` | 否 | 稳定 |
| 快速排序 | `O(nlogn)` | `O(n^2)` | `O(nlogn)` | 平均 `O(logn)`，最坏 `O(n)` | 是 | 不稳定 |
| 堆排序 | `O(nlogn)` | `O(nlogn)` | `O(nlogn)` | `O(1)` | 是 | 不稳定 |
| 计数排序 | `O(n+k)` | `O(n+k)` | `O(n+k)` | `O(n+k)` | 否 | 稳定 |
| 桶排序 | 和数据分布有关 | 取决于桶内排序 | `O(n+k)` | `O(n+k)` | 否 | 取决于桶内排序 |
| 基数排序 | `O(d(n+r))` | `O(d(n+r))` | `O(d(n+r))` | `O(n+r)` | 否 | 稳定 |

其中：

- `n` 表示数据规模。
- `k` 表示计数排序的键值范围大小，或桶排序中的桶数量，具体含义取决于算法。
- `d` 表示基数排序需要处理的最大位数。
- `r` 表示基数排序的基数；本文十进制实现中 `r = 10`。

## 分类与理论边界

比较类排序通过比较元素决定次序。在比较模型下，通用排序存在 `Ω(nlogn)` 的比较下界，但不要求输入值域或分布满足特殊条件。

非比较类排序利用键值范围、数值分布或数字位等额外信息，可以绕开比较模型下界，但通常需要额外空间，并且对输入类型、值域大小或分布作出限制。因此，「非比较排序」不等于无条件的线性时间排序：

- [[计数排序]] 的复杂度为 `O(n+k)`。
- [[桶排序]] 的效率取决于数据分布和桶内排序。
- [[基数排序]] 的复杂度为 `O(d(n+r))`。

## 各算法要点

### 冒泡排序

通过反复比较相邻元素并交换逆序对，将较大元素逐步移动到数组尾部。实现使用 `flag` 检测某一轮是否发生交换：若没有交换，则数组已经有序，可提前结束。该优化使已排序输入的最佳复杂度达到 `O(n)`。

### 选择排序

每轮从未排序区间寻找最小元素，再与区间首元素交换。无论输入排列如何都需要 `O(n^2)` 次比较，优点是额外空间为 `O(1)`，但交换操作可能改变相等元素的相对顺序。

### 插入排序

维护一个已经有序的前缀，将当前元素向左移动到正确位置。对已接近有序的数据较有优势，最佳复杂度为 `O(n)`，平均和最坏复杂度为 `O(n^2)`。

### 希尔排序

希尔排序由 Donald Shell 于 1959 年提出，是带递减增量序列的分组插入排序。本文实现使用：

```text
gap = n / 2, n / 4, ..., 1
```

该增量序列简单但并非最优，性能高度依赖增量序列；本文给出的最坏复杂度仍为 `O(n^2)`。

### 归并排序

基于 [[分治法]] 将数组递归拆成两个子数组，分别排序后再通过双指针合并。两个有序序列的合并也称为 2-路归并。代码使用额外数组，因此空间复杂度为 `O(n)`；合并时使用 `<=` 选择左侧元素，保持相等元素的相对顺序。

### 快速排序

通过 [[分区]] 将数组划分为基准值左侧和右侧的子区间，再递归处理两个区间。随机选择基准可以降低有序或逆序输入导致分区极不均衡的概率，但不能消除理论上的 `O(n^2)` 最坏情况。递归调用栈使平均空间复杂度为 `O(logn)`，最坏为 `O(n)`。

### 堆排序

先构建 [[大顶堆]]，再反复交换堆顶与无序区末尾元素，缩小堆范围并重新执行 `heapify`。堆排序时间复杂度在最好、平均和最坏情况下均为 `O(nlogn)`，额外空间复杂度为 `O(1)`，但不稳定。

### 计数排序

计数排序适用于取值范围可控的整数。实现依次执行计数、前缀和与倒序回放：

```java
for (int i = 0; i < arr.length; i++) {
    countArr[arr[i] - minValue] += 1;
}
for (int i = 1; i < countArr.length; i++) {
    countArr[i] += countArr[i - 1];
}
for (int i = arr.length - 1; i >= 0; i--) {
    int idx = countArr[arr[i] - minValue] - 1;
    result[idx] = arr[i];
    countArr[arr[i] - minValue] -= 1;
}
```

倒序遍历原数组是保持稳定性的关键。时间和空间复杂度均为 `O(n+k)`；当值域很大时，计数数组可能占用过多内存。

### 桶排序

桶排序通过映射函数将元素分配到数值范围桶中，再分别排序并按桶顺序收集。本文实现的桶索引为：

```java
idx = (element - minValue) / bucket_size;
```

实现要求 `bucket_size > 0`；桶内使用 `buckets.get(i).sort(Integer::compareTo)`，最后依次执行 `result.add(element)`。整体性能取决于映射函数、数据分布和桶内排序算法。当前实现的稳定性不能推广到所有桶排序实现，因为它依赖桶内排序的稳定性。

### 基数排序

本文实现采用十进制 [[最低有效位优先]]（LSD）策略，从个位开始逐位处理到最高位。每轮创建十个列表桶，按当前数字位分配元素，然后按桶顺序收集：

```java
public static int[] radixSort(int[] arr) {
    if (arr.length < 2) {
        return arr;
    }
    for (int element : arr) {
        if (element < 0) {
            throw new IllegalArgumentException("radixSort only supports non-negative integers");
        }
    }
    int N = 1;
    int maxValue = arr[0];
    for (int element : arr) {
        if (element > maxValue) {
            maxValue = element;
        }
    }
    while (maxValue / 10 != 0) {
        maxValue = maxValue / 10;
        N += 1;
    }
    for (int i = 0; i < N; i++) {
        List<List<Integer>> radix = new ArrayList<>();
        for (int k = 0; k < 10; k++) {
            radix.add(new ArrayList<Integer>());
        }
        for (int element : arr) {
            int idx = (element / (int) Math.pow(10, i)) % 10;
            radix.get(idx).add(element);
        }
        int idx = 0;
        for (List<Integer> l : radix) {
            for (int n : l) {
                arr[idx++] = n;
            }
        }
    }
    return arr;
}
```

该实现只支持非负整数，发现负数时抛出 `IllegalArgumentException`。稳定性依赖每轮分配与收集保持同一数字位上的原有相对顺序，复杂度为 `O(d(n+r))`，空间复杂度为 `O(n+r)`。

## 快速排序面试模板的边界

文章给出的另一种快速排序模板固定使用 `nums[right]` 作为 `pivot`：

```text
原数组区间：[left . right]
pivot：选择 nums[right]
less：指向“小于等于 pivot 区域”的下一个位置
i：从 left 扫到 right - 1

扫描结束后：
[left . less - 1] <= pivot
[less . right - 1] > pivot
把 pivot 换到 less，pivot 左右两边分别递归
```

实现时需要检查以下边界：

- 空数组和单元素数组。
- `left >= right` 的递归终止条件。
- 已排序数组和逆序数组。
- 大量重复元素导致二路分区不理想的情况。
- 随机选择 `pivot` 只能降低退化概率，不能删除 `O(n^2)` 最坏复杂度。
- 大量重复元素场景可进一步研究[[三路快速排序]]。

## 文章内待核查事项

1. 正文称基数排序每轮对 `radix` 使用「计数排序」，但实现实际使用十个 `List<Integer>` 桶，没有直接调用前文的 `countingSort`。
2. 面试复盘表列出九种算法，遗漏了前文十种算法中的希尔排序。
3. 桶排序的稳定性依赖当前桶内 `List.sort` 的实现和稳定性，不能作为所有桶排序实现的普遍性质。
4. `radixSort` 使用 `Math.pow(10, i)` 返回的 `double` 再转换为 `int`，对于接近 `Integer.MAX_VALUE` 的输入，其精度和溢出边界未在文章中讨论。
5. 文章元数据确认了 `2026-07-21` 的修改时间，但未确认首次发布日期。

## 参考链接

- <https://www.cnblogs.com/guoyaohua/p/8600214.html>
- <https://en.wikipedia.org/wiki/Sorting_algorithm>
- <https://sort.hust.cc/>

文章配图包括 `sort2.png`、`bubble_sort.gif`、`selection_sort.gif`、`insertion_sort.gif`、`shell_sort.png`、`merge_sort.gif`、`random_quick_sort.gif`、`heap_sort.gif`、`counting_sort.gif`、`bucket_sort.gif` 和 `radix_sort.gif`。
