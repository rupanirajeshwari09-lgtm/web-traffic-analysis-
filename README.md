<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Web Traffic Analytics Dashboard</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: Arial, sans-serif;
    }

    body{
      background:#f4f7fb;
      padding:20px;
    }

    h1{
      text-align:center;
      margin-bottom:25px;
      color:#222;
    }

    .dashboard{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:20px;
      margin-bottom:30px;
    }

    .card{
      background:white;
      padding:20px;
      border-radius:12px;
      box-shadow:0 4px 10px rgba(0,0,0,0.1);
      text-align:center;
    }

    .card h2{
      font-size:18px;
      color:#555;
      margin-bottom:10px;
    }

    .card p{
      font-size:28px;
      color:#007bff;
      font-weight:bold;
    }

    .section{
      background:white;
      padding:20px;
      border-radius:12px;
      margin-bottom:25px;
      box-shadow:0 4px 10px rgba(0,0,0,0.1);
    }

    .section h2{
      margin-bottom:15px;
      color:#333;
    }

    table{
      width:100%;
      border-collapse:collapse;
    }

    table th, table td{
      padding:12px;
      border-bottom:1px solid #ddd;
      text-align:left;
    }

    table th{
      background:#007bff;
      color:white;
    }

    .journey-step{
      display:flex;
      justify-content:space-between;
      align-items:center;
      padding:12px;
      background:#f1f5ff;
      border-radius:8px;
      margin-bottom:10px;
    }

    .drop{
      color:red;
      font-weight:bold;
    }

    footer{
      text-align:center;
      margin-top:20px;
      color:#666;
    }
  </style>
</head>

<body>

  <h1>Web Traffic Analytics Dashboard</h1>

  <!-- Analytics Cards -->
  <div class="dashboard">

    <div class="card">
      <h2>Total Page Views</h2>
      <p id="views">15,420</p>
    </div>

    <div class="card">
      <h2>Average Session Duration</h2>
      <p id="duration">4m 32s</p>
    </div>

    <div class="card">
      <h2>Bounce Rate</h2>
      <p id="bounce">38%</p>
    </div>

    <div class="card">
      <h2>Unique Visitors</h2>
      <p id="visitors">5,870</p>
    </div>

  </div>

  <!-- Traffic Sources -->
  <div class="section">
    <h2>Traffic Sources</h2>

    <table>
      <tr>
        <th>Source</th>
        <th>Visitors</th>
        <th>Conversion Rate</th>
      </tr>

      <tr>
        <td>Organic Search</td>
        <td>2,450</td>
        <td>4.2%</td>
      </tr>

      <tr>
        <td>Social Media</td>
        <td>1,320</td>
        <td>3.1%</td>
      </tr>

      <tr>
        <td>Direct Traffic</td>
        <td>980</td>
        <td>5.0%</td>
      </tr>

      <tr>
        <td>Email Campaign</td>
        <td>720</td>
        <td>6.3%</td>
      </tr>

    </table>
  </div>

  <!-- User Journey -->
  <div class="section">
    <h2>User Journey Mapping</h2>

    <div class="journey-step">
      <span>Homepage Visit</span>
      <span>100%</span>
    </div>

    <div class="journey-step">
      <span>Product Page Visit</span>
      <span>72%</span>
    </div>

    <div class="journey-step">
      <span>Add to Cart</span>
      <span>45%</span>
    </div>

    <div class="journey-step">
      <span>Checkout Page</span>
      <span>28%</span>
    </div>

    <div class="journey-step">
      <span>Purchase Completed</span>
      <span>18%</span>
    </div>

  </div>

  <!-- Drop Off Analysis -->
  <div class="section">
    <h2>Drop-Off Points</h2>

    <table>
      <tr>
        <th>Page</th>
        <th>Drop-Off Rate</th>
      </tr>

      <tr>
        <td>Homepage</td>
        <td class="drop">12%</td>
      </tr>

      <tr>
        <td>Product Details</td>
        <td class="drop">27%</td>
      </tr>

      <tr>
        <td>Cart Page</td>
        <td class="drop">38%</td>
      </tr>

      <tr>
        <td>Payment Page</td>
        <td class="drop">20%</td>
      </tr>

    </table>
  </div>

  <!-- Insights -->
  <div class="section">
    <h2>Insights & Recommendations</h2>

    <ul style="padding-left:20px; line-height:2;">
      <li>Improve cart page UI to reduce drop-off rate.</li>
      <li>Optimize product pages for better engagement.</li>
      <li>Increase email marketing campaigns due to high conversion rates.</li>
      <li>Enhance mobile responsiveness for longer session durations.</li>
    </ul>
  </div>

  <footer>
    Web Traffic Analytics Project © 2026
  </footer>

  <script>
    console.log("Web Traffic Analytics Dashboard Loaded Successfully");
  </script>

</body>
</html># web-traffic-analysis-