# Operation Open Bucket

There were many logs, so I merged all the JSON logs into one file. Then I filtered the combined file with `jq`.

**Q1:** `54.242.59.197`

![](../assets/rtr_a8a8b4d1ef.png)

First I filtered `sourceIPAddress` for suspicious events like `GetObject`, `CopyObject`, `PutUserPolicy`, and `CreateAccessKey`. Then I matched the output to the redacted constraints in the question.

**Q2:** `2023-11-02T14:52:03Z,prod-EC2-readonly_accessKeys.csv,anonymous`

![](../assets/rtr_27cfe143d8.png)

From the IP in Q1, I filtered which object was accessed, which user did it, and the timestamp, as the question asked. Tricky part: the account ID in the answer comes from `userIdentity.accountId`, not `recipientAccountId`. So the value is `anonymous`. Then I matched the output to the redacted constraints again.

**Q3:** `7`

![](../assets/rtr_e6ca91e15f.png)

I already had the IP and object. Now I just filtered the `*_accessKeys.csv` that was downloaded, and counted the lines with `wc -l`.

**Q4:** `instance-state-name:running`

![](../assets/rtr_22cbdb89dc.png)

For Q4, the question asks about EC2 filters, so I looked for EC2 events from the threat actor's IP. I focused on `DescribeInstances`, because that is the command usually used to enumerate instances.

**Q5:** `42`

![](../assets/rtr_d2a7e37e2d.png)

For Q5, I first found when the threat actor finally succeeded at privilege escalation. The success shows up as a `CreateAccessKey` event for user `forela-admin`.

From that, I got the success timestamp. Then I counted the failed events from the threat actor's IP before that timestamp. A failed event has an `errorCode` or `errorMessage`.
