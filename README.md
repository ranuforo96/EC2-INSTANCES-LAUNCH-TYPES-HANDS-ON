# EC2-INSTANCES-LAUNCH-TYPES-HANDS-ON
Insights into the different instances within AWS

Spot requests:

We can review pricing history for our EC2 instances

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/95932443-198d-4e5a-b697-931534688d06" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cd7186e0-00a7-4e49-9fe5-e10a7187f2bb" />

Select the drop-down arrow for "Date range", and we can review price evolution over a 3-month span

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a0dea3b6-77fd-42dd-adf1-7b5487b42a2a" />

While the black bar just over the 0.10 mark indicates the On-Demand price, running a c3.large instance keeps overall expenses low, delivering 65% to 72% in cost savings

Moving on, to request a spot instance we first need to close the pricing history pop up. Then we select Create Spot Fleet request

<img width="953" height="1080" alt="image" src="https://github.com/user-attachments/assets/2136a3c0-393f-49bd-9bd6-db51e999391d" />

You can now either use a launch template or manually configure your launch parameters—allowing you to select your own AMI, key pair, and other custom settings

<img width="962" height="1080" alt="image" src="https://github.com/user-attachments/assets/40175672-84cf-422a-b588-dee6a0ef9bc0" />

<img width="957" height="729" alt="image" src="https://github.com/user-attachments/assets/00811053-7d01-4810-8f18-f842cca01b71" />

Moving on to Request Details, you can either stick with the defaults or dial in specific settings—like setting a max price, choosing start and end times for the request, terminating instances when it expires, and attaching the EC2 instances to Classic Load Balancers or target groups

<img width="935" height="534" alt="image" src="https://github.com/user-attachments/assets/9a616fcb-9f6b-441e-8260-2572c0eea3b1" />

<img width="918" height="480" alt="image" src="https://github.com/user-attachments/assets/66731245-ab93-444e-b122-3584a71f594f" />

Next is Target Capacity, which lets you define the desired size of your Spot Fleet by instance count, vCPUs, or Memory (MiB)—depending on whether your workload prioritizes compute or RAM

For this example, I set the target to 10 vCPUs, enabled Maintain target capacity, and configured the interruption behavior to Terminate (rather than stop or hibernate)—noting there is also an option to rebalance capacity if needed

<img width="891" height="492" alt="image" src="https://github.com/user-attachments/assets/99dd8858-3096-4fc6-86ab-552075d0e7f1" />

<img width="898" height="504" alt="image" src="https://github.com/user-attachments/assets/ac779a7c-5d8f-43ed-b553-41bdd5a50ae9" />

<img width="922" height="408" alt="image" src="https://github.com/user-attachments/assets/c6de0260-cb15-46c7-bd21-f09d564da431" />

Now, under the Network settings, you can choose to launch in a specific VPC and the ability to choose which availability zones you want to launch in

<img width="885" height="424" alt="image" src="https://github.com/user-attachments/assets/1cda994e-7d3c-49a1-9a25-40d46795ede4" />

Then for the Instance type requirements we can choose between:

Instead of manually selecting specific instance types, you specify the attributes you require, and AWS will dynamically choose the optimal instance types for your Spot Fleet request. This approach gives you more flexibility and helps optimize for availability and cost

<img width="882" height="693" alt="image" src="https://github.com/user-attachments/assets/3d1e0c5f-450a-4dfa-a53b-60da8ee6cfcd" />

Based on what is specified in the image above will match the compute requirement

<img width="932" height="806" alt="image" src="https://github.com/user-attachments/assets/500c12e5-e57a-4b0a-a0de-0395d0f2d66d" />

For manual selection, you directly pick the exact instance types you need for your workload from a detailed list—like `c5.large` or `c3.xlarge` instead of letting AWS choose based on attributes. This gives you complete control over your hardware, which is great for specific architectural requirements or benchmarking

<img width="883" height="700" alt="image" src="https://github.com/user-attachments/assets/a9a5918e-154e-4489-b69d-c78a45ae9cac" />

Then, for the Allocation strategy you have three choices:

<img width="880" height="382" alt="image" src="https://github.com/user-attachments/assets/03a6e5ee-9c19-4fb7-80c8-652e22cecf65" />

"Capacity optimized," which is recommended since it launches instances based on the available Spot capacity to minimize interruptions

"Lowest price," which launches instances from the pools with the lowest price at that moment

"Diversified across instance pools," which balances your workload and reduces interruption risks by spreading instances across different pools. This setting is disabled by default unless you choose "Manually select instance types" in the prior step

<img width="932" height="802" alt="image" src="https://github.com/user-attachments/assets/5dd3e757-851b-4ac3-b638-738243ef4a51" />

<img width="887" height="380" alt="image" src="https://github.com/user-attachments/assets/e5d193c5-7646-4c1b-9915-ec9af1334038" />

Once this is completed you get a summary of your fleet request before it is launched:

<img width="884" height="264" alt="image" src="https://github.com/user-attachments/assets/1a80a1f6-c5dd-40fc-b525-909dbcc75254" />

If you want to launch a spot instance directly first toggle back to instances:

<img width="959" height="1080" alt="image" src="https://github.com/user-attachments/assets/3be566ab-bb10-4891-9bdd-e800a353ba1f" />

Select launch instances:

<img width="956" height="1080" alt="image" src="https://github.com/user-attachments/assets/27fb64c9-bfbd-43f8-8321-da552f6159bc" />

Scroll down on this page until you see "Advanced details" and click the dropdown arrow: 

<img width="517" height="74" alt="image" src="https://github.com/user-attachments/assets/416e7bd4-5b66-4eb6-a980-af34475bac94" />

You will find spot instances under "Purchasing option": 

<img width="511" height="304" alt="image" src="https://github.com/user-attachments/assets/0fac1bcc-ae99-4cd6-8b3a-762d6b4ff299" />

By default, the request for the Spot price is capped at the On-Demand price

<img width="487" height="306" alt="image" src="https://github.com/user-attachments/assets/dc9ba5f1-403b-4016-9877-4d2329f653e4" />

But this can also be customized by selecting "Customize Spot instance options":

<img width="2187" height="448" alt="image" src="https://github.com/user-attachments/assets/1d3c0f96-1b07-4ea8-8f05-1adcefb3581c" />

The customize option allows you to establish a maximum price per instance per hour:

<img width="937" height="271" alt="image" src="https://github.com/user-attachments/assets/90032f43-3564-4487-8bde-48350850386c" />

You can then pick your request type. The default is a one-time request, which automatically terminates the instance upon reclamation (the only allowed interruption behavior here). If you choose a persistent request instead, the instance will continue to return whenever price conditions are met. Persistent requests require setting a validity period either until a specific date or with no expiry along with an interruption behavior of stop or hibernate if the price rises above your max price

<img width="925" height="279" alt="image" src="https://github.com/user-attachments/assets/cb422e14-1e1d-46b4-b2d5-ae632d6090a5" />

<img width="911" height="258" alt="image" src="https://github.com/user-attachments/assets/3a5f68f1-74a7-4c0a-ab04-34790931e7e6" />

<img width="912" height="429" alt="image" src="https://github.com/user-attachments/assets/76675658-e85b-4774-850c-a116d6d28885" />

Moving on from Spot instances, we also have Reserved instances, which can be accessed in the left navigation pane and then click Purchase Reserved Instances:

<img width="939" height="1056" alt="image" src="https://github.com/user-attachments/assets/8b6fa61c-6171-4d30-8d0b-6bfc50230f51" />

Reserved Instances (RIs) give you a discounted hourly rate on Amazon EC2 in exchange for committing to use specific instance attributes for a 1 or 3 year term. They are a billing discount (not separate virtual machines) that automatically applies to matching running instances

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/86f5245d-46eb-4c3f-9eed-df004c72bbdc" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bdaa2394-86b0-4de1-ae77-952ac6eba0f3" />

Select your desired instance type and click Search to view available offerings by term, offering class, and payment option. Specify the quantity and click Add to cart to complete the Reserved Instance purchase

<img width="1440" height="698" alt="image" src="https://github.com/user-attachments/assets/192edfcd-7fc0-49a2-bf08-eb11b7961e1c" />

<img width="1559" height="797" alt="image" src="https://github.com/user-attachments/assets/1983b2ee-250c-40f9-907a-7e348e75b488" />

<img width="1310" height="736" alt="image" src="https://github.com/user-attachments/assets/177266b9-534a-4dc7-a120-e62403857bd2" />

<img width="1408" height="728" alt="image" src="https://github.com/user-attachments/assets/41cdda0a-fd1d-4046-b083-77d54e23e3a9" />

<img width="1553" height="794" alt="image" src="https://github.com/user-attachments/assets/def779a9-1d5b-4e1e-a6f5-44ebd732d910" />

<img width="1625" height="814" alt="image" src="https://github.com/user-attachments/assets/4e2ad08a-6785-4dff-b2f9-45c2de480ccf" />

Next we also have the Savings Plans. Savings Plans are a flexible pricing model offering lower rates on EC2, Fargate, and Lambda usage. In exchange for committing to a consistent amount of usage per hour for a one or three-year term, you receive automatic discounts without needing to modify your specific configurations

There are two main types: Compute Savings Plans, which cover various compute services for maximum flexibility, and EC2 Instance Savings Plans, which offer deeper discounts tied to specific instance families

<img width="1920" height="919" alt="image" src="https://github.com/user-attachments/assets/d21c4195-0211-4ac1-9990-5501fc6ad1cc" />

We also have Dedicated Hosts. Dedicated Hosts give you a physical server fully dedicated to your use, offering unique visibility and control over hardware. This is ideal for meeting strict compliance requirements or utilizing existing per-socket software licenses

The main trade-off is higher costs and the operational overhead of managing physical server placement

If you want to set up a Dedicated Host straight from this screen, start by clicking Allocate Dedicated Host. From there, you'll name it, pick an instance family like c5, and select an Availability Zone. That c5 host can then support multiple instance types—just adjust the remaining settings as you go and click Allocate to finish

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/6a2d4c74-01e9-4a5e-9dcd-2fe501f7f9ed" />

Lastly we have Capacity Reservations. Capacity Reservations ensure that compute capacity is guaranteed when you need to launch EC2 instances. For example, you can reserve four m5.2xlarge instances in us-east-1a so they are always available to you. You can choose whether the reservation ends manually or at a scheduled time. While this guarantees availability, you are billed for the reserved capacity whether you launch instances into it or not

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c34abbc8-4e48-4947-9328-198dc2926a28" />

<img width="958" height="926" alt="image" src="https://github.com/user-attachments/assets/5a290878-0e67-49cd-bee4-8b85e514c7da" />

Then you can also choose how the reservation ends. This can be done manually or at a specific time.

<img width="1593" height="773" alt="image" src="https://github.com/user-attachments/assets/8247ee4d-f6a7-4135-bc45-8ca74cc33d74" />
