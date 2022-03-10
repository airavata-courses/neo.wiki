# Testing Overview

### Hardware Resource Usage

<table>
<tbody>
<tr>
<td>
<p>Jetstream Instance</p>
</td>
<td>
<p>M3.medium</p>
</td>
</tr>
<tr>
<td>
<p>CPU Cores</p>
</td>
<td>
<p>8</p>
</td>
</tr>
<tr>
<td>
<p>RAM</p>
</td>
<td>
<p>30 GB (out of which 11 GB is used by instance buffer/cache)</p>
</td>
</tr>
<tr>
<td>
<p>Disk</p>
</td>
<td>
<p>40 GB</p>
</td>
</tr>
</tbody>
</table>

### Number of Requests Tested for Each Microservice

<table>
<tbody>
<tr>
<td>
<p>Data Service</p>
</td>
<td>
<p>Up to 100 requests</p>
</td>
</tr>
<tr>
<td>
<p>Auth Service</p>
</td>
<td>
<p>Up to 250,000 requests</p>
</td>
</tr>
<tr>
<td>
<p>Registry Service</p>
</td>
<td>
<p>Up to 250,000 requests</p>
</td>
</tr>
<tr>
<td>
<p>User Service</p>
</td>
<td>
<p>Up to 250,000 requests</p>
</td>
</tr>
<tr>
<td>
<p>Database Service</p>
</td>
<td>
<p>Up to 250,000 requests</p>
</td>
</tr>
<tr>
<td>
<p>Gateway Service</p>
</td>
<td>
<p>Up to 250,000 requests</p>
</td>
</tr>
<tr>
<td>
<p>Frontend Service</p>
</td>
<td>
<p>Up to 250,000 requests</p>
</td>
</tr>
<tr>
<td>
<p>Metadata Service</p>
</td>
<td>
<p>Up to 250,000 requests</p>
</td>
</tr>
</tbody>
</table>

### Expected Throughput

We expect the microservice throughput scores to be significantly higher (10 times more) than our data service which is our heaviest microservice doing most of the heavy lifting in terms of fetching the data from S3 buckets and generating the graph based on the user input query at the ‘/widget’ endpoint.

### Estimated Usage of Resources

All microservices except the data service, operate with low RAM utilization which is maximum 250Mi. Data service utilizes the entire 5000 Mi allocated for each pod in the pod definition file.