# How to allow phase, depending on quests status.

## add data to conditions table
> insert variables into conditions table based off what you are tying to do
[documentation](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/2130002/conditions)

```sql
INSERT INTO `world`.`conditions`
(
`SourceTypeOrReferenceId`,
`SourceGroup`, 
`SourceEntry`, 
`ConditionTypeOrReference`, 
`ConditionValue1`, 
`NegativeCondition`, 
`Comment`
)
VALUES
(26, 13845, 10424, 8, 54951, 1, 'Allow Phase 13619 if Quest 58208 is complete');
```
### grouped conditions
> if you want to add additional conditions to the same group, use the elsegroup column
[documentation](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/2130002/conditions)

```sql
UPDATE `world`.`conditions` 
SET `ElseGroup`=1 
WHERE `SourceTypeOrReferenceId`=26 
AND `SourceGroup`=13845 
AND `SourceEntry`=10424 
AND `SourceId`=0 
AND `ElseGroup`=0 
AND `ConditionTypeOrReference`=8 
AND `ConditionTarget`=0 
AND `ConditionValue1`=54951 
AND `ConditionValue2`=0 
AND `ConditionValue3`=0;
```