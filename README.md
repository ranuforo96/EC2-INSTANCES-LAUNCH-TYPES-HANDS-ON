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

Next, we have Request Details, which has a default setting or can be configured more precisely such as setting max price, request valid from and until dates and times, and termination of the instances when the request expires, and the ability to link the EC2 instances to one or more classic load balancers or target groups

<img width="935" height="534" alt="image" src="https://github.com/user-attachments/assets/9a616fcb-9f6b-441e-8260-2572c0eea3b1" />

<img width="918" height="480" alt="image" src="https://github.com/user-attachments/assets/66731245-ab93-444e-b122-3584a71f594f" />
