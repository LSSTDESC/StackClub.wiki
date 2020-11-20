Welcome to "Stack Club meets DC2". We can use this wiki to add notes that are specific to DESC. 

If you want to obtain "write" access to this repo, please visit the [LSSTDESC/stackclub](https://github.com/orgs/LSSTDESC/teams/stackclub/members) team and click the "Request to join" button on the upper right.

## Migrate to using DESC env + DC2 data

For Python environment, I found the kernel `desc-stack-weekly-latest` works well for most notebooks. 

Once you switch to `desc-stack-weekly-latest`, you can then load DC2 DR6 WFD repo easily with

```python
import desc_dc2_dm_data
butler = desc_dc2_dm_data.get_butler("2.2i_dr6_wfd")
```

Other technical changes needed:

- Many Stack Club notebooks use HSC filters. Change the filter names back to `ugrizy`. 
- For `calexp`, one usually needs to change `ccd` to `detector` in the data ID. 

Most difficult part however is to find the right tract/patch/visit that can demonstrate the same idea of the original notebooks.
Sometime this is straightforward but sometimes one needs to look around to find the appropriate example.  

**Important**: When ready to open a PR, make sure you pick `LSSTDESC/StackClub` as your base, not `LSSTScienceCollaborations/StackClub`.