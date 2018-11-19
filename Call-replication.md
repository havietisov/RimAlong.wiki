The entire mod networking is built around of feature that enforces certain methods to be invoked at every client no matter what. This is called "invocation replication" and it's done via Harmony patching (yes, mod patches itself). Here's an example of such patch : 
```CSharp
ParrotWrapper.ParrotPatchExpressiontarget<Action<Bill_Production, int>>((Bill_Production bill, int count) => BillRepeatModeUtilityPatch.SetBillTargetCount(bill, count));
```