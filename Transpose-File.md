## Transpose File
### Question
Given a text file file.txt, transpose its content.

You may assume that each row has the same number of columns and each field is separated by the ' ' character.

For example, if file.txt has the following content:

    name age
    alice 21
    ryan 30
Output the following:

    name alice ryan
    age 21 30
### Solution
#### awk 多维数组
```bash
awk '{
    for(i=1;i<=NF;i++){
        array[NR,i] = $i
    }
}
END{
    for(i=1;i<=NF;i++){
        str=array[1,i]
        for(j=2;j<=NR;j++){
            str=str" "array[j,i]
        }
        print str
    }
}' file.txt
```

### [back](shell)
 