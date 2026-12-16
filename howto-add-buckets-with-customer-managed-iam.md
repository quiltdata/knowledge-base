# How do I add buckets to Quilt when my organization denies IAM writes?

## Tags

`aws`, `iam`, `scp`, `buckets`, `roles`, `permissions`, `cloudformation`, `terraform`

## Summary

By default, Quilt updates IAM policies in your AWS account when an admin adds or removes a bucket or edits a role. If your organization denies those writes, for example with a service control policy (SCP), adding a bucket fails. Quilt can build your stack's template with **customer-managed IAM** instead: you list the stack's buckets in a stack parameter, your stack update writes the policies, and Quilt itself writes no IAM. This article shows how to turn the mode on, and how to add and remove buckets once it is on.

---

## Who needs this

This article applies if your stack's template has a parameter named `CustomerManagedIamBuckets`. If it does not and your organization denies IAM writes, [contact Quilt support](mailto:support@quilt.bio): Quilt turns the mode on in your template.

## What changes

- **A bucket needs a stack update before you can add it to Quilt.** Its name goes into `CustomerManagedIamBuckets` first.
- **Removing a bucket from Quilt does not revoke the stack's access to it.** Removing it from the parameter revokes access to its objects.
- **Roles and policies stay in the catalog.** You create and edit them in **Admin → Users and roles** as before, within the limit on [buckets per role](#limits).
- **Taking a bucket away from a role can take up to an hour to reach its users**, because sessions they already have keep their permissions until they expire.
- **Users of roles created in Quilt query package metadata in the [stack-wide package tables](https://docs.quilt.bio/quilt-platform/advanced/iceberg-tables#stack-wide-package-tables).** They can no longer query the per-bucket tables and views, such as `<bucket>_package_entry` or `<bucket>_objects-view`.

The principal that updates your stack still has to be allowed to write IAM, as for any update of the stack.

## Turn it on

1. In **Admin → Buckets**, write down every bucket. In **Admin → Users and roles**, write down the ARN of every role whose source is **Custom** and whose ARN is in another AWS account. If a role whose source is **Quilt** has more buckets than the [limit](#limits), contact Quilt support before the update: its users would lose access to all of its buckets.
2. From now until the update has finished, do not add or remove buckets or edit roles and policies in Quilt.
3. Update the stack to the template that has the mode, and set both parameters in the same update:
   - `CustomerManagedIamBuckets`: the bucket names from step 1 and any bucket you want to add next, separated by commas, with no spaces. Quilt's built-in roles, `ReadQuiltBucket` and `ReadWriteQuiltBucket`, reach every bucket in this list, even one not added to Quilt, so list only buckets meant for Quilt, within the [limit on the list](#limits). The parameter takes lowercase letters, digits, dots and hyphens; for an older bucket with capital letters or underscores in its name, contact Quilt support first.
   - `CustomerManagedIamCrossAccountRoleArns`: the role ARNs from step 1, in the same format. Leave it empty if there are none.

   In Terraform, set them in the module's `parameters`, then run `terraform apply`.
4. [Check the update](#check-the-update).
5. Add a bucket from the list in **Admin → Buckets**, or open one that is already there, and confirm that its files show.

**A bucket you leave out of the list stops working in Quilt for everyone**, and `CustomerManagedIamBuckets` is empty by default. To fix it, add the bucket to the parameter and update the stack again.

**If this first update fails and rolls back**, the buckets already in Quilt and the roles from other AWS accounts can stop working, because Quilt is not allowed to restore the old policies. Contact Quilt support before you run the update again.

## Check the update

After the stack update, a task named `registry_reconcile` brings the rest of the stack in line. The stack update does not wait for it and does not report its failure. On one of Quilt's internal stacks it ran for 32 minutes; the time grows with your buckets and packages.

Find the task. ECS lists a stopped task for at least an hour:

```bash
aws ecs list-tasks --cluster <stack-name> --region <region> \
  --family <stack-name>-registry-reconcile --desired-status STOPPED
```

If the list is empty, the task is still running (look for it with `--desired-status RUNNING`) or stopped too long ago. Every update that changes one of the two parameters starts a new task, so if several are listed, use the one that started after this update. Read its start time and exit code, which should be `0`:

```bash
aws ecs describe-tasks --cluster <stack-name> --region <region> --tasks <task-arn> \
  --query 'tasks[].[startedAt,containers[0].exitCode]' --output text
```

Then look for anything your parameters leave out. This command needs AWS CLI version 2. Set `--since` to reach back to the start of the stack update:

```bash
aws logs tail <stack-name> --region <region> --since 3h \
  --log-stream-name-prefix registry/registry_reconcile/ \
  --filter-pattern '?"Quilt cannot" ?"needs session policies"'
```

If the exit code is `0` and that period covers the task's whole run, no output means that nothing is left out. Otherwise:

| The log says | What to do |
| --- | --- |
| `Buckets not in the stack's CustomerManagedIamBuckets parameter, which Quilt cannot reach` | Add the buckets to the parameter and update the stack, or remove them from Quilt. |
| `Roles not in the stack's CustomerManagedIamCrossAccountRoleArns parameter, which Quilt cannot assume` | Add the role ARNs to the parameter and update the stack, or delete the roles in Quilt. |
| `role <name> ... needs session policies of <N> characters` | Give the role fewer buckets: see [Limits](#limits). Until then its users can lose access to its buckets. |

If the exit code is not `0`, send the task's log to Quilt support.

## Add a bucket

1. Add the bucket's name to `CustomerManagedIamBuckets`, update the stack and wait until the update has completed.
2. Add the bucket in **Admin → Buckets**.
3. In **Admin → Users and roles**, give the roles that need it access to the bucket. The built-in roles already have it, and a role whose source is **Custom** gets it from its own IAM policies.

If Quilt answers `Bucket <name> is not in this stack's CustomerManagedIamBuckets parameter`, the update in step 1 has not completed or the name is misspelled in the list.

## Remove a bucket

1. Remove the bucket in **Admin → Buckets**. Quilt stops showing and indexing it, but the built-in roles and Quilt's own services can still reach it.
2. Remove its name from `CustomerManagedIamBuckets` and update the stack. This revokes access to its objects. Quilt's services can still list the bucket and set its event notifications, as they can for any bucket in the stack's account.

Keep this order: a bucket that is still in Quilt but not in the list shows errors to its users.

## Use a role from another AWS account

1. Add the role's ARN to `CustomerManagedIamCrossAccountRoleArns` and update the stack.
2. Create the role in **Admin → Users and roles** with that ARN.

After you delete such a role in Quilt, remove its ARN from the parameter too: until then the stack is still allowed to assume it. A role in the stack's own account needs no entry.

## Limits

- **Buckets per role.** A role created in Quilt holds about 10 to 24 buckets. This is an estimate for bucket names of 15 to 40 characters: long names, write access and your own policies attached to the role lower it. Quilt refuses an edit that takes a role past the limit. Split the buckets across several roles.
- **Buckets per stack.** The list holds about 50 to 89 buckets, an estimate for the same name lengths, and fewer in AWS GovCloud. It is bounded by [IAM's 6,144-character limit](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html) on the policy made from it; past that, the stack update fails. Contact Quilt support before you get there.

## Turn it off

Contact Quilt support first. Going back to a template without the mode needs IAM writes allowed for Quilt again, and a maintenance window: buckets, roles from other AWS accounts, and roles created while the mode was on do not work until the `registry_reconcile` task has run.
