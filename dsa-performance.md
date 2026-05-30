# Query
```sql
CREATE TABLE my_progress (
    id INT PRIMARY KEY AUTO_INCREMENT,
    problem_name VARCHAR(200) UNIQUE,
    problem_link VARCHAR(500) UNIQUE,
    code_link VARCHAR(500) UNIQUE,
    platform VARCHAR(50) ,
    topic VARCHAR(100) NOT NULL,
    company_tags VARCHAR(200),
    my_approach VARCHAR(100) NOT NULL,
    time_complexity VARCHAR(30) NOT NULL,
    space_complexity VARCHAR(30) NOT NULL,
    time_taken_mins INT CHECK (time_taken_mins > 0),
    mistakes TEXT,
    understanding ENUM('bad', 'good', 'perfect') NOT NULL,
    revision_count INT DEFAULT 0 NOT NULL CHECK (revision_count >= 0),
    last_revised DATE NOT NULL,
    
    INDEX idx_topic (topic),
    INDEX idx_understanding (understanding),
    INDEX idx_last_revised (last_revised)
);
```

# Sample Input pattern
```
INSERT INTO my_progress (problem_name, problem_link, code_link, platform, topic, company_tags, my_approach, time_complexity, space_complexity, time_taken_mins, mistakes, understanding, revision_count, last_revised) VALUES
('Two Sum', 'https://leetcode.com/problems/two-sum/', 'https://github.com/yourname/two-sum.py', 'leetcode', 'array.hashmap', 'google,amazon', 'hashmap', 'O(n)', 'O(n)', 12, 'none', 'perfect', 3, '2025-05-30');

INSERT INTO my_progress (problem_name, problem_link, code_link, platform, topic, company_tags, my_approach, time_complexity, space_complexity, time_taken_mins, mistakes, understanding, revision_count, last_revised) VALUES
('Binary Search', 'https://leetcode.com/problems/binary-search/', 'https://github.com/yourname/binary-search.py', 'leetcode', 'array.searching', 'microsoft', 'binary search', 'O(log n)', 'O(1)', 8, 'off by one error', 'good', 2, '2025-05-28');

INSERT INTO my_progress (problem_name, problem_link, code_link, platform, topic, company_tags, my_approach, time_complexity, space_complexity, time_taken_mins, mistakes, understanding, revision_count, last_revised) VALUES
('Trapping Rainwater', 'https://leetcode.com/problems/trapping-rain-water/', 'https://github.com/yourname/trapping-rain.py', 'leetcode', 'array.twopointers', 'google,meta,amazon', 'two pointers', 'O(n)', 'O(1)', 55, 'left/right max concept confused', 'bad', 1, '2025-05-25');

INSERT INTO my_progress (problem_name, problem_link, code_link, platform, topic, company_tags, my_approach, time_complexity, space_complexity, time_taken_mins, mistakes, understanding, revision_count, last_revised) VALUES
('Reverse String', 'https://leetcode.com/problems/reverse-string/', 'https://github.com/yourname/reverse-string.py', 'leetcode', 'string.twopointers', 'none', 'two pointers', 'O(n)', 'O(1)', 3, 'none', 'perfect', 1, '2025-05-29');

INSERT INTO my_progress (problem_name, problem_link, code_link, platform, topic, company_tags, my_approach, time_complexity, space_complexity, time_taken_mins, mistakes, understanding, revision_count, last_revised) VALUES
('Merge Intervals', 'https://leetcode.com/problems/merge-intervals/', 'https://github.com/yourname/merge-intervals.py', 'leetcode', 'array.intervals', 'google,amazon', 'sort + merge', 'O(n log n)', 'O(n)', 25, 'forgot to sort first', 'good', 2, '2025-05-27');

INSERT INTO my_progress (problem_name, problem_link, code_link, platform, topic, company_tags, my_approach, time_complexity, space_complexity, time_taken_mins, mistakes, understanding, revision_count, last_revised) VALUES
('Sliding Window Maximum', 'https://leetcode.com/problems/sliding-window-maximum/', 'https://github.com/yourname/sliding-max.py', 'leetcode', 'array.slidingwindow', 'amazon,meta', 'deque', 'O(n)', 'O(k)', 50, 'deque concept completely new', 'bad', 1, '2025-05-20');

INSERT INTO my_progress (problem_name, problem_link, code_link, platform, topic, company_tags, my_approach, time_complexity, space_complexity, time_taken_mins, mistakes, understanding, revision_count, last_revised) VALUES
('Maximum Subarray', 'https://leetcode.com/problems/maximum-subarray/', 'https://github.com/yourname/kadane.py', 'leetcode', 'array.kadane', 'microsoft,google', 'kadane algorithm', 'O(n)', 'O(1)', 15, 'negative number handling', 'perfect', 3, '2025-05-29');

INSERT INTO my_progress (problem_name, problem_link, code_link, platform, topic, company_tags, my_approach, time_complexity, space_complexity, time_taken_mins, mistakes, understanding, revision_count, last_revised) VALUES
('Linked List Cycle', 'https://leetcode.com/problems/linked-list-cycle/', 'https://github.com/yourname/cycle-detection.py', 'leetcode', 'linked list', 'amazon', 'floyd cycle', 'O(n)', 'O(1)', 20, 'slow-fast pointer logic', 'good', 2, '2025-05-26');

INSERT INTO my_progress (problem_name, problem_link, code_link, platform, topic, company_tags, my_approach, time_complexity, space_complexity, time_taken_mins, mistakes, understanding, revision_count, last_revised) VALUES
('Valid Parentheses', 'https://leetcode.com/problems/valid-parentheses/', 'https://github.com/yourname/valid-paren.py', 'leetcode', 'stack', 'google,amazon', 'stack', 'O(n)', 'O(n)', 10, 'empty string edge case', 'perfect', 2, '2025-05-28');

INSERT INTO my_progress (problem_name, problem_link, code_link, platform, topic, company_tags, my_approach, time_complexity, space_complexity, time_taken_mins, mistakes, understanding, revision_count, last_revised) VALUES
('Word Search', 'https://leetcode.com/problems/word-search/', 'https://github.com/yourname/word-search.py', 'leetcode', 'matrix.backtracking', 'microsoft,meta', 'backtracking dfs', 'O(m*n*4^L)', 'O(L)', 60, 'visited array reset logic', 'bad', 1, '2025-05-22');
```

# Sample table
| id | problem_name | problem_link | code_link | platform | topic | company_tags | my_approach | time_complexity | space_complexity | time_taken_mins | mistakes | understanding | revision_count | last_revised |
|----|--------------|--------------|------------|-----------|--------|---------------|--------------|-----------------|------------------|-----------------|------------|----------------|----------------|--------------|
| 1 | Two Sum | https://leetcode.com/problems/two-sum/ | https://github.com/yourname/two-sum.py | leetcode | array.hashmap | google,amazon | hashmap | O(n) | O(n) | 12 | none | perfect | 3 | 2025-05-30 |
| 2 | Binary Search | https://leetcode.com/problems/binary-search/ | https://github.com/yourname/binary-search.py | leetcode | array.searching | microsoft | binary search | O(log n) | O(1) | 8 | off by one error | good | 2 | 2025-05-28 |
| 3 | Trapping Rainwater | https://leetcode.com/problems/trapping-rain-water/ | https://github.com/yourname/trapping-rain.py | leetcode | array.twopointers | google,meta,amazon | two pointers | O(n) | O(1) | 55 | left/right max concept confused | bad | 1 | 2025-05-25 |
| 4 | Reverse String | https://leetcode.com/problems/reverse-string/ | https://github.com/yourname/reverse-string.py | leetcode | string.twopointers | none | two pointers | O(n) | O(1) | 3 | none | perfect | 1 | 2025-05-29 |
| 5 | Merge Intervals | https://leetcode.com/problems/merge-intervals/ | https://github.com/yourname/merge-intervals.py | leetcode | array.intervals | google,amazon | sort + merge | O(n log n) | O(n) | 25 | forgot to sort first | good | 2 | 2025-05-27 |
| 6 | Sliding Window Maximum | https://leetcode.com/problems/sliding-window-maximum/ | https://github.com/yourname/sliding-max.py | leetcode | array.slidingwindow | amazon,meta | deque | O(n) | O(k) | 50 | deque concept completely new | bad | 1 | 2025-05-20 |
| 7 | Maximum Subarray | https://leetcode.com/problems/maximum-subarray/ | https://github.com/yourname/kadane.py | leetcode | array.kadane | microsoft,google | kadane algorithm | O(n) | O(1) | 15 | negative number handling | perfect | 3 | 2025-05-29 |
| 8 | Linked List Cycle | https://leetcode.com/problems/linked-list-cycle/ | https://github.com/yourname/cycle-detection.py | leetcode | linked list | amazon | floyd cycle | O(n) | O(1) | 20 | slow-fast pointer logic | good | 2 | 2025-05-26 |
| 9 | Valid Parentheses | https://leetcode.com/problems/valid-parentheses/ | https://github.com/yourname/valid-paren.py | leetcode | stack | google,amazon | stack | O(n) | O(n) | 10 | empty string edge case | perfect | 2 | 2025-05-28 |
| 10 | Word Search | https://leetcode.com/problems/word-search/ | https://github.com/yourname/word-search.py | leetcode | matrix.backtracking | microsoft,meta | backtracking dfs | O(m*n*4^L) | O(L) | 60 | visited array reset logic | bad | 1 | 2025-05-22 |



# When too Use which query

## 🚀 DAILY QUERIES

| Query | Why | What It Tells You |
|--------|-----|-------------------|
| Problems needing immediate revision (#2.1) | Know what to practice today | Bad/good problems you haven't revised recently |
| What to revise today (#8) | Personalized revision plan | Priority problems based on understanding + last revised |
| Gaps in practice (#7.3) | Check consistency | Days since last solved problem |

## 📊 WEEKLY QUERIES (Every Sunday)

| Query | Why | What It Tells You |
|--------|-----|-------------------|
| Current status summary (#1.1) | Overall progress | Total problems vs mastered vs needs work |
| Weekly activity (#7.1 – last 7 days) | Check consistency | Problems solved each day this week |
| Performance summary (#9) | Weekly report card | Problems solved, mastery rate, newly mastered |
| Speed improvement (#6.1) | Measure progress | Average solving time improvement |

##🎯 MONTHLY QUERIES (Deep Analysis)

| Query | Why | What It Tells You |
|--------|-----|-------------------|
| Best topics (#3.1) | Identify strengths | Topics with highest mastery |
| Weakest topics (#3.2) | Find weak areas | Topics with most bad understanding |
| Detailed subtopic breakdown (#3.3) | Granular analysis | Perfect/good/bad count per subtopic |
| Most effective approaches (#4.1) | Understand what works | Approaches with lowest time + highest mastery |
| Approaches needing improvement (#4.2) | Find weak solving patterns | Approaches where you struggle |

## 🏢 BEFORE INTERVIEW QUERIES

| Query | Why | What It Tells You |
|--------|-----|-------------------|
| Problems by company (#5.1) | Company-specific prep | Problems grouped by company tag |
| Company-wise mastery (#5.2) | Measure interview readiness | Ready vs needs revision |
| Target company revision (#5.3) | Focused preparation | Problems for a specific company (e.g., Google) |

## 💪 MOTIVATION BOOST QUERIES

| Query | Why | What It Tells You |
|--------|-----|-------------------|
| Top 5 fastest solves (#6.3) | Build confidence | Problems solved quickly |
| Best topics (#3.1) | See strengths | High mastery topics |
| Improvement over time (#1.2) | Track growth | Monthly increase in perfected problems |

## ⚠️ MONITORING QUERIES

| Query | Why | What It Tells You |
|--------|-----|-------------------|
| Overdue revision (#2.2) | Avoid forgetting | Problems not revised in 30+ days |
| Problems taking too long (#6.2) | Find bottlenecks | Problems taking >30 minutes |
| Best solving days (#7.2) | Optimize study schedule | Most productive days |

## 📈 PLANNING QUERIES

| Query | Why | What It Tells You |
|--------|-----|-------------------|
| Weakest topics (#3.2) | Plan next focus area | Topics needing attention |
| Approaches needing improvement (#4.2) | Improve weak methods | Problem-solving techniques to study |
| Spaced repetition schedule (#2.3) | Plan revisions | Future revision timing |





# Performance Tracking Queries

## 1. DASHBOARD (Overall Progress)

### Current status summary
```sql
SELECT 
    COUNT(*) as total_problems,
    SUM(CASE WHEN understanding = 'perfect' THEN 1 ELSE 0 END) as mastered,
    SUM(CASE WHEN understanding = 'good' THEN 1 ELSE 0 END) as almost_there,
    SUM(CASE WHEN understanding = 'bad' THEN 1 ELSE 0 END) as needs_work,
    ROUND(SUM(CASE WHEN understanding = 'perfect' THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 1) as mastery_percentage
FROM my_progress;
```
### Improvement over time (weekly)
```sql
SELECT 
    DATE_FORMAT(last_revised, '%Y-%m') as month,
    COUNT(*) as problems_solved,
    SUM(CASE WHEN understanding = 'perfect' THEN 1 ELSE 0 END) as perfected,
    ROUND(AVG(time_taken_mins), 1) as avg_time_mins
FROM my_progress 
GROUP BY DATE_FORMAT(last_revised, '%Y-%m')
ORDER BY month DESC;
```


## 2. REVISION PRIORITY (What to practice now)

### Problems needing immediate revision
```sql
SELECT 
    problem_name,
    topic,
    understanding,
    last_revised,
    DATEDIFF(CURRENT_DATE, last_revised) as days_ago,
    revision_count
FROM my_progress 
WHERE understanding IN ('bad', 'good')
ORDER BY 
    CASE understanding WHEN 'bad' THEN 1 ELSE 2 END,
    last_revised ASC
LIMIT 10;
```

### Overdue revision (not revised in 30+ days)
```sql
SELECT 
    problem_name,
    topic,
    understanding,
    last_revised,
    DATEDIFF(CURRENT_DATE, last_revised) as days_since_revision
FROM my_progress 
WHERE last_revised <= DATE_SUB(CURRENT_DATE, INTERVAL 30 DAY)
ORDER BY last_revised ASC;
```

### Spaced repetition schedule (by understanding level)
```sql
SELECT 
    problem_name,
    topic,
    understanding,
    last_revised,
    CASE 
        WHEN understanding = 'bad' THEN DATE_ADD(last_revised, INTERVAL 3 DAY)
        WHEN understanding = 'good' THEN DATE_ADD(last_revised, INTERVAL 14 DAY)
        WHEN understanding = 'perfect' THEN DATE_ADD(last_revised, INTERVAL 60 DAY)
    END as next_review_date
FROM my_progress 
ORDER BY next_review_date ASC;
```


## 3. TOPIC ANALYSIS (Strengths & Weaknesses)

### Best topics (highest mastery)
```sql
SELECT 
    SUBSTRING_INDEX(topic, '.', 1) as main_topic,
    COUNT(*) as total,
    SUM(CASE WHEN understanding = 'perfect' THEN 1 ELSE 0 END) as mastered,
    ROUND(SUM(CASE WHEN understanding = 'perfect' THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 1) as mastery_rate
FROM my_progress 
GROUP BY SUBSTRING_INDEX(topic, '.', 1)
HAVING total >= 3
ORDER BY mastery_rate DESC;
```

### Weakest topics (need focus)
```sql
SELECT 
    SUBSTRING_INDEX(topic, '.', 1) as main_topic,
    COUNT(*) as total,
    SUM(CASE WHEN understanding = 'bad' THEN 1 ELSE 0 END) as struggling,
    ROUND(SUM(CASE WHEN understanding = 'bad' THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 1) as struggle_rate
FROM my_progress 
GROUP BY SUBSTRING_INDEX(topic, '.', 1)
ORDER BY struggle_rate DESC;
```

### Detailed subtopic breakdown
```sql
SELECT 
    topic,
    COUNT(*) as solved,
    SUM(CASE WHEN understanding = 'perfect' THEN 1 ELSE 0 END) as perfect,
    SUM(CASE WHEN understanding = 'good' THEN 1 ELSE 0 END) as good,
    SUM(CASE WHEN understanding = 'bad' THEN 1 ELSE 0 END) as bad,
    ROUND(AVG(time_taken_mins), 1) as avg_time
FROM my_progress 
GROUP BY topic
ORDER BY perfect DESC, bad ASC;
```

## 4. APPROACH ANALYSIS (How you solve)

### Most effective approaches (lowest time, high understanding)
```sql
SELECT 
    my_approach,
    COUNT(*) as times_used,
    ROUND(AVG(time_taken_mins), 1) as avg_time,
    SUM(CASE WHEN understanding = 'perfect' THEN 1 ELSE 0 END) as mastered_count
FROM my_progress 
GROUP BY my_approach
HAVING times_used >= 2
ORDER BY avg_time ASC;
```

### Approaches needing improvement
```sql
SELECT 
    my_approach,
    COUNT(*) as total,
    SUM(CASE WHEN understanding = 'bad' THEN 1 ELSE 0 END) as failed,
    ROUND(AVG(time_taken_mins), 1) as avg_time
FROM my_progress 
WHERE understanding = 'bad'
GROUP BY my_approach
ORDER BY failed DESC;
```

## 5. COMPANY PREPARATION (Interview focus)

### Problems by company (priority for interviews)
```sql
SELECT 
    company_tags,
    problem_name,
    topic,
    understanding,
    problem_link
FROM my_progress 
WHERE company_tags IS NOT NULL AND company_tags != 'none'
ORDER BY 
    CASE understanding WHEN 'bad' THEN 1 WHEN 'good' THEN 2 ELSE 3 END,
    company_tags;
```

### Company-wise mastery status
```sql
SELECT 
    company_tags,
    COUNT(*) as total,
    SUM(CASE WHEN understanding = 'perfect' THEN 1 ELSE 0 END) as ready_for_interview,
    SUM(CASE WHEN understanding = 'bad' THEN 1 ELSE 0 END) as need_revision
FROM my_progress 
WHERE company_tags IS NOT NULL AND company_tags != 'none'
GROUP BY company_tags
ORDER BY ready_for_interview DESC;
```

### Target company revision list (e.g., Google)
```sql
SELECT 
    problem_name,
    topic,
    understanding,
    CASE 
        WHEN understanding = 'bad' THEN 'REVISE NOW'
        WHEN understanding = 'good' THEN 'Review once'
        ELSE 'Ready'
    END as status
FROM my_progress 
WHERE company_tags LIKE '%google%'
ORDER BY 
    CASE understanding WHEN 'bad' THEN 1 WHEN 'good' THEN 2 ELSE 3 END;
```

## 6. SPEED & PERFORMANCE TRACKING

```Speed improvement over time
sql
SELECT 
    DATE_FORMAT(last_revised, '%Y-%m') as month,
    COUNT(*) as problems,
    ROUND(AVG(time_taken_mins), 1) as avg_time,
    ROUND(MIN(time_taken_mins), 1) as fastest,
    ROUND(MAX(time_taken_mins), 1) as slowest
FROM my_progress 
GROUP BY DATE_FORMAT(last_revised, '%Y-%m')
ORDER BY month DESC; 
```

### Problems taking too long (>30 mins)
```sql
SELECT 
    problem_name,
    topic,
    time_taken_mins,
    understanding,
    revision_count
FROM my_progress 
WHERE time_taken_mins > 30
ORDER BY time_taken_mins DESC;
```

### Your top 5 fastest solves (confidence boosters)
```sql
SELECT 
    problem_name,
    topic,
    time_taken_mins,
    understanding
FROM my_progress 
WHERE understanding = 'perfect'
ORDER BY time_taken_mins ASC
LIMIT 5;
```

## 7. CONSISTENCY TRACKING

### Daily/Weekly activity
```sql
SELECT 
    DATE(last_revised) as date,
    COUNT(*) as problems_solved
FROM my_progress 
WHERE last_revised >= DATE_SUB(CURRENT_DATE, INTERVAL 30 DAY)
GROUP BY DATE(last_revised)
ORDER BY date DESC;
```

### Best solving days (most productive)
```sql
SELECT 
    DAYNAME(last_revised) as day_of_week,
    COUNT(*) as total_solved,
    ROUND(AVG(time_taken_mins), 1) as avg_time
FROM my_progress 
GROUP BY DAYNAME(last_revised)
ORDER BY total_solved DESC;
```

### Gaps in practice (days without solving)
```sql
SELECT 
    DATEDIFF(CURRENT_DATE, MAX(last_revised)) as days_since_last_problem
FROM my_progress;
```


## 8. SMART REVISION PLAN

### What to revise today (personalized)
```sql
SELECT 
    problem_name,
    topic,
    understanding,
    revision_count,
    CASE 
        WHEN understanding = 'bad' THEN 'HIGH PRIORITY - Revise today'
        WHEN understanding = 'good' AND revision_count < 3 THEN 'MEDIUM - Revise this week'
        ELSE 'LOW - Review monthly'
    END as priority,
    problem_link
FROM my_progress 
WHERE 
    (understanding = 'bad') OR
    (understanding = 'good' AND last_revised <= DATE_SUB(CURRENT_DATE, INTERVAL 14 DAY)) OR
    (understanding = 'perfect' AND last_revised <= DATE_SUB(CURRENT_DATE, INTERVAL 60 DAY))
ORDER BY 
    CASE understanding WHEN 'bad' THEN 1 WHEN 'good' THEN 2 ELSE 3 END,
    last_revised ASC
LIMIT 10;
```

## 9. PERFORMANCE SUMMARY (Weekly Report)
```sql
SELECT 
    '=== WEEKLY REPORT ===' as report,
    COUNT(*) as problems_solved_this_week
FROM my_progress 
WHERE last_revised >= DATE_SUB(CURRENT_DATE, INTERVAL 7 DAY)

UNION ALL

SELECT 
    'Newly mastered this week',
    COUNT(*)
FROM my_progress 
WHERE understanding = 'perfect' 
  AND last_revised >= DATE_SUB(CURRENT_DATE, INTERVAL 7 DAY)

UNION ALL

SELECT 
    'Current mastery rate',
    ROUND(SUM(CASE WHEN understanding = 'perfect' THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 1)
FROM my_progress

UNION ALL

SELECT 
    'Total revision count',
    SUM(revision_count)
FROM my_progress

UNION ALL

SELECT 
    'Average solving time',
    ROUND(AVG(time_taken_mins), 1)
FROM my_progress;
```






