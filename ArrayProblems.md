# ArrayProblems.md

## Comprehensive Documentation of DSA Solutions

### 1. Two Sum
**Problem Statement:** Given an array of integers, return indices of the two numbers such that they add up to a specific target.

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Pseudocode:**
```
function twoSum(nums, target):
    map = {}
    for i in range(length(nums)):
        complement = target - nums[i]
        if complement in map:
            return [map[complement], i]
        map[nums[i]] = i
```

**Example Dry Run:**
Input: nums = [2, 7, 11, 15], target = 9
Output: [0, 1]

### 2. Group Anagrams
**Problem Statement:** Given an array of strings, group anagrams together.

**Time Complexity:** O(n * k log k)
**Space Complexity:** O(n * k)

**Pseudocode:**
```
function groupAnagrams(strs):
    map = {}
    for str in strs:
        key = sort(str)
        if key not in map:
            map[key] = []
        map[key].append(str)
    return map.values()
```

**Example Dry Run:**
Input: strs = ["eat", "tea", "tan", "ate", "nat", "bat"]
Output: [["eat","tea","ate"],["tan","nat"],["bat"]]

### 3. Contains Duplicates
**Problem Statement:** Given an integer array, return true if any value appears at least twice.

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Pseudocode:**
```
function containsDuplicate(nums):
    set = {}
    for num in nums:
        if num in set:
            return true
        set.add(num)
    return false
```

**Example Dry Run:**
Input: nums = [1, 2, 3, 1]
Output: true

### 4. Contains Nearby Duplicates
**Problem Statement:** Given an array of integers, find out whether there are two distinct indices i and j in the array such that nums[i] == nums[j] and the absolute difference between i and j is at most k.

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Pseudocode:**
```
function containsNearbyDuplicate(nums, k):
    map = {}
    for i in range(length(nums)):
        if nums[i] in map and i - map[nums[i]] <= k:
            return true
        map[nums[i]] = i
    return false
```

**Example Dry Run:**
Input: nums = [1, 2, 3, 1], k = 3
Output: true

### 5. Product of Array Except Self
**Problem Statement:** Given an integer array nums, return an array answer such that answer[i] is equal to the product of all the elements of nums except nums[i].

**Time Complexity:** O(n)
**Space Complexity:** O(1) (output array not included)

**Pseudocode:**
```
function productExceptSelf(nums):
    output = [1] * length(nums)
    prefix = 1
    for i in range(length(nums)):
        output[i] = prefix
        prefix *= nums[i]
    suffix = 1
    for i in range(length(nums) - 1, -1, -1):
        output[i] *= suffix
        suffix *= nums[i]
    return output
```

**Example Dry Run:**
Input: nums = [1, 2, 3, 4]
Output: [24, 12, 8, 6]

### 6. Longest Substring Without Repeating Characters
**Problem Statement:** Given a string, find the length of the longest substring without repeating characters.

**Time Complexity:** O(n)
**Space Complexity:** O(min(n, m))

**Pseudocode:**
```
function lengthOfLongestSubstring(s):
    map = {}
    left = right = 0
    maxLength = 0
    while right < length(s):
        if s[right] in map:
            left = max(left, map[s[right]] + 1)
        map[s[right]] = right
        maxLength = max(maxLength, right - left + 1)
        right += 1
    return maxLength
```

**Example Dry Run:**
Input: s = "abcabcbb"
Output: 3

### 7. Valid Anagram
**Problem Statement:** Given two strings, return true if they are anagrams of each other.

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Pseudocode:**
```
function isAnagram(s, t):
    if length(s) != length(t):
        return false
    count = [0] * 26
    for i in range(length(s)):
        count[ord(s[i]) - ord('a')] += 1
        count[ord(t[i]) - ord('a')] -= 1
    return all(x == 0 for x in count)
```

**Example Dry Run:**
Input: s = "anagram", t = "nagaram"
Output: true

### 8. Top K Frequent Elements
**Problem Statement:** Given a non-empty array of integers, return the k most frequent elements.

**Time Complexity:** O(n log k)
**Space Complexity:** O(n)

**Pseudocode:**
```
function topKFrequent(nums, k):
    freqMap = {}
    for num in nums:
        freqMap[num] = freqMap.get(num, 0) + 1
    return nlargest(k, freqMap.keys(), key=freqMap.get)
```

**Example Dry Run:**
Input: nums = [1,1,1,2,2,3], k = 2
Output: [1, 2]

### 9. Longest Consecutive Sequence
**Problem Statement:** Given an unsorted array of integers, find the length of the longest consecutive elements sequence.

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Pseudocode:**
```
function longestConsecutive(nums):
    numSet = set(nums)
    longestStreak = 0
    for num in numSet:
        if num - 1 not in numSet:
            currentNum = num
            currentStreak = 1
            while currentNum + 1 in numSet:
                currentNum += 1
                currentStreak += 1
            longestStreak = max(longestStreak, currentStreak)
    return longestStreak
```

**Example Dry Run:**
Input: nums = [100, 4, 200, 1, 3, 2]
Output: 4 
