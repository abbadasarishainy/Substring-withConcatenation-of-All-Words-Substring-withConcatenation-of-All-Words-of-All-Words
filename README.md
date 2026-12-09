#Substring withConcatenation of All Words
Substring withConcatenation of All Words
class Solution(object):
    def findSubstring(self, s, words):
        """
        :type s: str
        :type words: List[str]
        :rtype: List[int]
        """
        from collections import Counter
        if not s or not words:
            return []
        word_len = len(words[0])
        word_count = len(words)
        total_len = word_len * word_count
        word_freq = Counter(words)
        res = []
        for offset in range(word_len):
            left = offset
            curr_freq = Counter()
            count = 0
            for j in range(offset, len(s) - word_len + 1, word_len):
                word = s[j:j + word_len]
                if word in word_freq:
                    curr_freq[word] += 1
                    count += 1
                    while curr_freq[word] > word_freq[word]:
                        left_word = s[left:left + word_len]
                        curr_freq[left_word] -= 1
                        count -= 1
                        left += word_len
                    if count == word_count:
                        res.append(left)
                else:
                    curr_freq.clear()
                    count = 0
                    left = j + word_len
        return res