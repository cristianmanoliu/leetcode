# LeetCode

Java 17 multi-module Maven project containing solutions and JUnit 5 / AssertJ unit tests for the [LeetCode 75](https://leetcode.com/studyplan/leetcode-75/) study plan.

## Structure

- `pom.xml` — parent POM (Java 17, JUnit Jupiter 5.9.2, AssertJ 3.24.2, Log4j 2.20.0)
- `leetcode-75/` — Maven module with solutions under `io.github.cristianmanoliu` and matching tests in `src/test/java`

## Topics and Solutions (`leetcode-75`)

- **`array_string`** — `CanPlaceFlowers`, `GreatestCommonDivisorOfStrings`, `IncreasingTripletSubsequence`, `KidsWithTheGreatestNumberOfCandies`, `MergeStringsAlternately`, `ProductOfArrayExceptSelf`, `ReverseVowelsOfAString`, `ReverseWordsInAString`, `StringCompression`
- **`two_pointers`** — `ContainerWithMostWater`, `IsSubsequence`, `MaxNumberOfKSumPairs`, `MoveZeroes`
- **`sliding_window`** — `LongestSubArrayOf1sAfterDeletingOneElement`, `MaxConsecutiveOnes`, `MaximumAverageSubarrayI`, `MaximumNumberOfVowels`
- **`prefix_sum`** — `FindPivotIndex`, `FindTheHighestAltitude`
- **`hashmap_set`** — `DetermineIfTwoStringsAreClose`, `EqualRowAndColumnPairs`, `FindTheDifferenceOfTwoArrays`, `UniqueNumberOfOccurrences`
- **`stack`** — `AsteroidCollision`, `DecodeString`, `RemoveStarsFromAString`
- **`queue`** — `Dota2Senate`, `RecentCounter`
- **`linked_list`** — `DeleteTheMiddleNodeOfALinkedList` (with `ListNode` and `ListNodeTestUtils`)
- **`uncategorized`** — `TopKFrequentElements`

## Build and Test

Requires JDK 17+ and Maven.

```sh
mvn test
mvn -pl leetcode-75 test
```
