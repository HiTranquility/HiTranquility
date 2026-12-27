<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Tranquility. A still lake under a pale moon, and one long line that comes down to touch the water.">
</picture>

I'm a backend engineer in Ho Chi Minh City, finishing my B.Eng. in Software Engineering at HCMUTE in December 2026.
I build the part of a system people only notice when it fails: the stock count that stays right, the order that
arrives once, the payment that is safe to retry.

**[Résumé](CV.pdf)** &nbsp;·&nbsp; **[How I work](WORK.md)** &nbsp;·&nbsp; Open to backend and cloud roles

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/iplms-dark.svg">
  <img src="assets/iplms-light.svg" width="100%" alt="IPLMS. Six arched parking bays standing in still water. Five hold a car, and one line runs through all six to a blue light in the free bay.">
</picture>

**A smart parking system, and my capstone.** I lead a team of two. It recognises number plates, including two-line
ones, handles bookings and payments, and has a chatbot that can answer questions but can never change a booking or
a payment.

Six bays for six services: API, AI, web, mobile, analytics and deployment. The line running through them is the one
set of gRPC contracts they share.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/iplms-measured-dark.svg">
  <img src="assets/iplms-measured-light.svg" width="100%" alt="Measured: 16 of 20 unsafe chatbot answers blocked, and 0 of 15 safe answers blocked by mistake.">
</picture>

<sub>From a 95-case test set written by an agent.</sub>

<sub>NestJS · FastAPI · gRPC · ONNX Runtime · React · Flutter · PostgreSQL · pgvector · ClickHouse · Helm</sub>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/eshop-dark.svg">
  <img src="assets/eshop-light.svg" width="100%" alt="E-Shop. Two hundred fine threads fall towards still water. Fifty of them reach it, and each leaves a small blue light.">
</picture>

**An e-commerce and affiliate platform on AWS.** I built it on my own, and during my internship at AWS Vietnam I led
the two-person team that took it from localhost to the cloud.

The picture is a test I ran. Two hundred threads for two hundred buyers, all at once. Fifty reach the water, because
there were fifty units in stock.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/eshop-measured-dark.svg">
  <img src="assets/eshop-measured-light.svg" width="100%" alt="Measured: 200 buyers for 50 units leave 0 in stock. 1,000 events sent, 1,000 arrived. 64% fewer instance-hours.">
</picture>

<sub><b>Stock:</b> 3 of 3 runs, after fixing a lost update; the fix is merged into the develop branch. <b>Events:</b> each of 3 runs, through a dropped connection and two ten-second outages; one event was handled twice in one run. Test environment, not live traffic. <b>Hours:</b> preview machines are designed to run only in weekday office hours. From the planned schedule, not a bill; not applied yet.</sub>

<sub>.NET · React · Redis · RabbitMQ · Terraform · ECS · RDS · ALB · GitHub Actions · Playwright</sub>

<br/>

### How I work

When something breaks, I write a test that fails first, then fix it. I use Claude Code and Codex every day, and the
one who writes is never the one who checks. Every number above comes with its source and its limits in
**[WORK.md](WORK.md#evidence)**. The code for both projects is available on request.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/line-dark.svg">
  <img src="assets/line-light.svg" width="100%" alt="">
</picture>
