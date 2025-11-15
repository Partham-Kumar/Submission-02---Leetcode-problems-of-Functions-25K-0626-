# Submission-02---Leetcode-problems-of-Functions-25K-0626-
1.Move Zeroes
Code:
void moveZeroes(int* nums,int numsSize){
    int nonZeroId=0;
    for (int i=0;i<numsSize;i++){
        if (nums[i]!=0){
            if (i!=nonZeroId){
                int temp=nums[i];
                nums[i]=nums[nonZeroId];
                nums[nonZeroId]=temp;
            }
            nonZeroId++;
        }
    }
}
2.Reverse String
Code:
void reverseString(char*s,int sSize) {
    int start=0;
    int end=sSize-1;
    while (start<end){
        char temp=s[start];
        s[start]=s[end];
        s[end]=temp;
        start++;
        end--;
    }
}
3.Remove duplicates from sorted array
Code:
int removeDuplicates(int* nums,int numsSize){
    if (numsSize==0){
        return 0;
    }
    int k=1;
    for (int i=1;i<numsSize;i++){
        if (nums[i]!=nums[k-1]){
            nums[k]=nums[i];
            k++;
        }
    }
    return k;
}
Links:
1.https://leetcode.com/problems/move-zeroes/submissions/1830585570?authuser=0
2.https://leetcode.com/problems/reverse-string/submissions/1830585735?authuser=0
3.https://leetcode.com/problems/remove-duplicates-from-sorted-array/submissions/1830585953?authuser=0
