<p align="center">
  <img src="Banner.png" alt="Motorcycle Parts Sales Analysis banner" width="600">
</p>

# Analyzing Students' Mental Health

SQL analysis of a 2018 student survey from an international university in Japan, looking at whether length of stay affects the mental health of international students.

## Contents

- [Background](#background)
- [Data](#data)
- [Question](#question)
- [Query](#query)
- [Steps](#steps)
- [Result](#result)
- [Findings](#findings)
- [Credit](#credit)

## Background

The university surveyed its students in 2018 and published a study a year later. The study found that international students have a higher risk of mental health difficulties than the general population. It also found that two things are linked to depression:

- **Social connectedness:** feeling part of a social group
- **Acculturative stress:** the stress of joining a new culture

## Data

The analysis uses these columns from the `students` table:

| Column | Description |
|---|---|
| `inter_dom` | Type of student, international (`Inter`) or domestic (`Dom`) |
| `stay` | Length of stay in years |
| `todep` | Depression score (PHQ-9 test). Higher means more symptoms |
| `tosc` | Social connectedness score (SCS test). Higher means more connected |
| `toas` | Acculturative stress score (ASISS test). Higher means more stress |

The survey has 268 students, and 201 of them are international. The data file is not included here because it holds personal survey answers.

## Question

**How do the average depression, social connectedness and acculturative stress scores of international students change with length of stay?**

## Query

```sql
SELECT stay, 
       COUNT(*) AS count_int,
       ROUND(AVG(todep), 2) AS average_phq, 
       ROUND(AVG(tosc), 2) AS average_scs, 
       ROUND(AVG(toas), 2) AS average_as
FROM students
WHERE inter_dom = 'Inter'
GROUP BY stay
ORDER BY stay DESC;
```

## Steps

- Use **WHERE** to keep only international students.
- Use **GROUP BY** to group them by length of stay in years.
- Use **COUNT** to get the number of students in each group.
- Use **AVG** to get the average of each test score, and **ROUND** to show 2 decimal places.
- Use **ORDER BY** with **DESC** to show the longest stay first.

## Result

| stay | count_int | average_phq | average_scs | average_as |
|---:|---:|---:|---:|---:|
| 10 | 1 | 13 | 32 | 50 |
| 8 | 1 | 10 | 44 | 65 |
| 7 | 1 | 4 | 48 | 45 |
| 6 | 3 | 6 | 38 | 58.67 |
| 5 | 1 | 0 | 34 | 91 |
| 4 | 14 | 8.57 | 33.93 | 87.71 |
| 3 | 46 | 9.09 | 37.13 | 78 |
| 2 | 39 | 8.28 | 37.08 | 77.67 |
| 1 | 95 | 7.48 | 38.11 | 72.8 |

## Findings

- **Years 1 to 3:** the average depression score rises each year, from 7.48 to 8.28 to 9.09.
- **Year 4:** among the groups with more than one student, this one has the highest average stress (87.71) and the lowest average social connectedness (33.93). It has only 14 students.
- **5 years or more:** acculturative stress is lower for most of the longest-staying students. Averages are between 45 and 65 for years 6, 7, 8 and 10, compared with 72.8 to 87.71 in years 1 to 4. This suggests that students may adapt to the new culture over time. Year 5 is the exception at 91. Depression scores show no clear pattern, ranging from 0 to 13. This is based on 7 students, so it is an early sign and not proof.
- **Overall:** scores do change with length of stay, but the differences in the larger groups are small. This query compares averages, so it does not show that length of stay causes them.

## Credit

The dataset and question are from DataCamp's "Analyzing Students' Mental Health" project.
