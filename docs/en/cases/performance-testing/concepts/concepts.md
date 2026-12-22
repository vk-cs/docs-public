You can test the performance of the VK Cloud platform using the testing methodologies developed by VK Tech. With their help, you will get objective data that you can then compare with the results of other cloud platforms.

To make the performance comparison objective, use the same testing methodologies on all platforms of interest.

## Resources and components for testing {params[anchor=test_item_selection]}



<info>


This article was translated with the help of artificial intelligence.

</info>

To find out what the VK Cloud platform components are really capable of, use high-performance processors for testing. On the VK Cloud platform, the following resources are available for these purposes:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 16.6666%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Resource type</th>
<th class="tableblock halign-left valign-top">Clock frequency</th>
<th class="tableblock halign-left valign-top">Possible configurations</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">FREQ high-frequency aggregates with Intel(R) Xeon(R) Platinum 8380 CPU (Intel Ice Lake) processor</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">\~3.4 GHz</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">up to 24 vCPU, up to 256 GB RAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">HEAVY aggregates for high-load services with Intel(R) Xeon(R) Platinum 8380 CPU (Intel Ice Lake) processor</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">\~3 GHz</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">up to 64 vCPU, from 64 to 512 GB RAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Dedicated host with a hypervisor and Intel(R) Xeon(R) Platinum 8380 CPU (Intel Ice Lake) processor</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">up to 148 vCPU, up to 2 TB RAM</p></td>
</tr>
</tbody>
</table>

Components available for testing on dedicated resources:

* compute processors;
* random access memory;
* disk subsystem;
* networks.

## Testing procedure {params[anchor=test_order]}

1. Contact technical support or the customer success manager from VK Cloud with a request to allocate the necessary resources for testing.
1. Prepare the testing infrastructure in the VK Cloud management console (create a test VM, configure the network, connect the required services).
1. Perform testing of the required components.
1. Record the testing results so that you can then compare them with the performance of other cloud platforms.

    <warn>

    

    To make the performance comparison objective, use the same testing methodologies on all platforms of interest.

    

    </warn>

1. Delete the resources created during testing if they are no longer needed.