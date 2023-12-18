# Testing

## Source Code

[GitHub Repository Link](https://github.com/DominikWojciechowski/AzureInfraConcepts/tree/main/Networking/LoadBalancers)

## Architecture

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/ece73767-6f0f-4847-8fbb-08595da8b049)

## Latency testing

Assumptions
 - Tool: K6
 - Users: 10
 - Duration: 30s 
 - Testing Location: Poland, Warsaw
 
<table>
    <thead>
        <tr>
            <th></th>
            <th>Average [ms]</th>
            <th>Minimum [ms]</th>
            <th>Median [ms]</th>
            <th>Maximum [ms]</th>
            <th>p(90) [ms]</th>
            <th>p(95) [ms]</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>VM 001 - EU</td>
            <td>25.11</td>
            <td>17.39</td>
            <td>24.75</td>
            <td>32.33</td>
            <td>28.12</td>
            <td>29.30</td>
        </tr>
         <tr>
            <td>VM 002 - EU</td>
            <td>24.02</td>
            <td>18.00</td>
            <td>23.94</td>
            <td>29.15</td>
            <td>26.56</td>
            <td>27.79</td>
        </tr>
 <tr>
            <td>VM 003 - US</td>
            <td>105.61</td>
            <td>99.54</td>
            <td>105.38</td>
            <td>119.69</td>
            <td>109.36</td>
            <td>110.63</td>
        </tr>
        <tr>
            <td>VM 004 - US</td>
            <td>104.91</td>
            <td>102.44</td>
            <td>104.83</td>
            <td>110.93</td>
            <td>106.61</td>
            <td>107.38</td>
        </tr>
        <tr>
            <td>Load Balancer - Regional - EU (both VM are ON)</td>
            <td>22.71</td>
            <td>13.48</td>
            <td>22.68</td>
            <td>27.68</td>
            <td>24.59</td>
            <td>25.50</td>
        </tr>
        <tr>
            <td>Load Balancer - Regional - EU (VM 002 is OFF)</td>
            <td>24.47</td>
            <td>18.05</td>
            <td>22.91</td>
            <td>62.79</td>
            <td>29.11</td>
            <td>34.44</td>
        </tr>
        <tr>
            <td>Load Balancer - Regional - US (both VM are ON)</td>
            <td>104.58</td>
            <td>98.77</td>
            <td>104.31</td>
            <td>112.27</td>
            <td>107.21</td>
            <td>108.43</td>
        </tr>
        <tr>
            <td>Load Balancer - Regional - US (VM 002 is OFF)</td>
            <td>105.12</td>
            <td>91.6</td>
            <td>105.14</td>
            <td>115.45</td>
            <td>107.78</td>
            <td>108.77</td>
        </tr>
        <tr>
            <td>Load Balancer - Global (EU VM only, US VMs are OFF)</td>
            <td>23.82</td>
            <td>19.68</td>
            <td>23.29</td>
            <td>34.8</td>
            <td>26.42</td>
            <td>30.21</td>
        </tr>
        <tr>
            <td>Load Balancer - Global (US VM only, EU VMs are OFF)</td>
            <td>103.92</td>
            <td>98.51</td>
            <td>103.62</td>
            <td>109.9</td>
            <td>106.18</td>
            <td>107.14</td>
        </tr>
       <tr>
            <td>Traffic Manger - EU Only</td>
            <td>23.13</td>
            <td>19.28</td>
            <td>22.87</td>
            <td>41.15</td>
            <td>25.26</td>
            <td>26.48</td>
        </tr>
       <tr>
            <td>Traffic Manger - US Only</td>
            <td>104.84</td>
            <td>101.52</td>
            <td>104.68</td>
            <td>111.38</td>
            <td>107.07</td>
            <td>108.32</td>
        </tr>
 <tr>
            <td>Front Door - EU Only</td>
            <td>368.7</td>
            <td>20.64</td>
            <td>28.05</td>
            <td>9 000.36</td>
            <td>51.37</td>
            <td>77.11</td>
        </tr>
<tr>
            <td>Front Door - US Only</td>
            <td>112.6</td>
            <td>100.79</td>
            <td>107.45</td>
            <td>230.27</td>
            <td>116.01</td>
            <td>131.9</td>
        </tr>
    </tbody>
</table>