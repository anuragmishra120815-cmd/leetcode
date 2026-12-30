<h2><a href="https://leetcode.com/problems/two-sum/">1. Two Sum</a></h2>
<h3>Easy</h3>
<hr>
<p><strong>Approach:</strong> Use an unordered map to store each number and its index. For every element, check whether its complement (<code>target - nums[i]</code>) has already been seen.</p>
<p><strong>Time Complexity:</strong> O(n) average</p>
<p><strong>Space Complexity:</strong> O(n)</p>