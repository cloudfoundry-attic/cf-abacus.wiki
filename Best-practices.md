# Acknowledgement
Ensure that you have received acknowledgement after sending your usage data. If you receive 5XX response you need to resend your usage.

# Buffer billing-related data
Metering data related to billing is quite important. Therefore it's required to ensure that it is processed by Abacus. To do so you need to receive acknowledgement from Abacus that the data is received and processed. 

A best practice is to be prepared for the case when your data is either rejected, due to service overload, or did not reached Abacus due to network instabilities. You can implement:
- a mechanism that checks whether the metering data has been received by Abacus
- a storage/buffer for metering data that has not been received
- exponential retry logic for resending the data

Refer to [Dealing with Network Issues](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Dealing-with-Network-Issues) for information on some of the possible ways to handle network instabilities.

# Plans Update
Due to limitation in current Abacus implementation, it's best to update plans as rarely as possible. Most convenient time to do this is in the beginning of the month. The reason behind this is that the new plan will be effective immediately and you might have inconsistent monthly report

# Time-based metrics
If you want to provide time-based metrics, you need to consider a "renewer component", that should take care for resubmitting cross-month usage data. This is required as Abacus uses different databases for each month.

# Related Links

[Create a Resource provider](Creating-a-Resource-Provider)  
[Submitting Usage](Submitting-Usage)   
[Security](Security)