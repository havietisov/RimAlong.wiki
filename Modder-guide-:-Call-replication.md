The entire mod networking is built around of feature that enforces certain methods to be invoked at every client no matter what. Lets call this 'call replication' and call that a day. It's done via Harmony patching (yes, mod patches itself). Here's an example of such patch : 
```CSharp
ParrotWrapper.ParrotPatchExpressiontarget<Action<Bill_Production, int>>((Bill_Production bill, int count) => BillRepeatModeUtilityPatch.SetBillTargetCount(bill, count));
```  
`BillRepeatModeUtilityPatch.SetBillTargetCount` is a static method, that does very simple thing - assigns a value to variable : 

```CSharp
[MethodImpl(MethodImplOptions.NoInlining)]
public static void SetBillRepeatType(Bill_Production bill, BillRepeatModeDef repeatMode)
{
    bill.repeatMode = repeatMode;
}

```