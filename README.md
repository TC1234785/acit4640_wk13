- When is the state file created?

The state file is typically created on the first write (e.g. running `terraform apply` for the first time) to store the current state of the infrastructure.

- When is the lock file present?

The lock file is present when a Terraform operation that modifies the state is in progress, such as during `terraform apply`, preventing concurrent operations from corrupting the state.

- Is the lock file always in the bucket after it is created?

No, the lock file is not always present in the bucket. It is created temporarily during operations that modify the state and is removed once the operation is complete.

Terraform State File Screenshot
![alt text](state-file.png)

Terraform State & Lock File Screenshot
![alt text](lock-file.png)

Please note that for the bucket name, we had to make multiple changes, so it does not match our provider.tf file.



