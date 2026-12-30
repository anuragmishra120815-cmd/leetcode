<h2><a href="https://leetcode.com/problems/valid-anagram/">242. Valid Anagram</a></h2>
<h3>Easy</h3>
<hr>
<p><strong>Approach:</strong> Count the frequency of each lowercase English letter in the first string, then subtract the frequencies from the second string. All counts must be zero.</p>
<p><strong>Time Complexity:</strong> O(n)</p>
<p><strong>Space Complexity:</strong> O(1), using a fixed array of 26 letters</p>
<p><em>Assumption: Inputs contain lowercase English letters.</em></p>