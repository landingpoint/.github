## Platform (Terraform) PR

### What & why
<!-- Summary + linked Jira key -->

### Changes

### Plan output
<!-- Paste the relevant `terraform plan` summary (resources to add/change/destroy) -->

### Platform checklist
- [ ] `ci/lint` (`terraform fmt -check`) and `ci/test` (`terraform validate`) green
- [ ] `terraform plan` reviewed; blast radius understood (no unexpected destroys)
- [ ] No state or secrets committed; `.terraform.lock.hcl` updated if providers changed
- [ ] Provider/TF versions pinned in `versions.tf`
- [ ] Reusable pieces placed under `modules/`
