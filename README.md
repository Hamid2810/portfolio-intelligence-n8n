# Portfolio Intelligence Engine

Real-time portfolio analytics system combining automated data pipelines, discounted cash flow valuation, and risk-adjusted investment recommendations.

## Overview

Built as a production-grade demonstration of quantitative finance principles applied through workflow automation. Processes live market data across a diversified 10-stock portfolio, calculating intrinsic values and generating actionable investment signals.

**Portfolio Value**: ~$25,000+ tracked | **Analysis Frequency**: On-demand execution

## Core Capabilities

### Portfolio Management
- Real-time position tracking with live market prices via Finnhub API
- Automated PnL calculation (absolute $ and percentage returns)
- Portfolio-level performance attribution and risk metrics
- Best/worst performer identification with alert generation

### Valuation Analysis
- **DCF Model Implementation**: 5-year discounted cash flow projections
  - Free cash flow estimation from revenue per share data
  - WACC discounting at 9% (customizable)
  - Terminal value calculation with 3% perpetual growth
- **Relative Valuation**: PEG ratios, P/E ratios, Price-to-Book multiples
- **Intrinsic Value Gaps**: Quantifies over/undervaluation vs. market price

### Investment Decision Framework
- **Recommendation Engine**: STRONG BUY / BUY / HOLD / REDUCE / SELL signals
- **Risk Scoring**: Composite metric combining valuation gaps and growth quality
- **Sentiment Classification**: BULLISH / POSITIVE / NEUTRAL / NEGATIVE / BEARISH

## Technical Architecture

**Automation Platform**: n8n (self-hosted workflow orchestration)  
**Data Source**: Finnhub Stock API (real-time quotes + fundamental metrics)  
**Storage & Visualization**: Google Sheets (3-tab dashboard architecture)  
**Computation**: JavaScript (financial modeling + portfolio math)


Manual Trigger → Portfolio Data Extraction → API Data Fetch (parallel)
→ Data Merge → Financial Calculations → Multi-Sheet Output

### Portfolio Holdings & Performance
![Portfolio Tab](Portfolio_tab.png)
*Live tracking of 10 equity positions with entry prices, current values, and PnL metrics*

### DCF Valuation & Investment Recommendations  
![Stock Analysis Tab](Stock_Analysis_Tab.png)
*Intrinsic value calculations with buy/sell signals based on valuation gaps*

### Daily Portfolio Summary
![Daily Metrics Tab](Daily_Metrics_Tab.png)
*Aggregated portfolio value, best/worst performers, and alert count*

## Financial Methodology

| Component | Implementation |
|-----------|----------------|
| **DCF Growth Rate** | 8% annual (industry-adjusted) |
| **Discount Rate (WACC)** | 9% (risk-adjusted cost of capital) |
| **Terminal Growth** | 3% perpetuity |
| **FCF Margin** | 15% of revenue per share |
| **Valuation Threshold** | ±20% triggers strong buy/sell |

**Risk Score Calculation**: Inverse of composite value score (0-100 scale)  
**Sentiment Logic**: Multi-factor scoring combining PEG ratios and valuation gaps

## Implementation Guide

### Prerequisites
- n8n instance (local or cloud)
- Google Sheets API credentials
- Finnhub API key (free tier: 60 calls/min)

n8n UI → Import → Select Portfolio-Intelligence-Master.json


2. **Configure Credentials**
- Add Google Sheets OAuth2 credentials in n8n
- Add Finnhub API key in HTTP Request nodes

3. **Prepare Google Sheet**
- Create sheet with tabs: `Portfolio`, `Stock_Analysis`, `Daily_Metrics`
- In `Portfolio` tab, add columns: `Ticker`, `Quantity`, `Entry_Price`
- Populate with your holdings

4. **Update Node Settings**
- In "Get row(s) in sheet" node: Set your Sheet ID
- In 3x "Append or update row" nodes: Map to correct sheet tabs

5. **Execute Workflow**
- Click "Execute workflow" to populate all tabs
- Refresh Google Sheet to view results

## Project Context

Developed as part of MSc Finance application portfolio to demonstrate:
- **Quantitative Finance**: DCF modeling, valuation theory, portfolio math
- **Technical Implementation**: API integration, data processing, automation
- **Systems Thinking**: End-to-end pipeline from data source to decision output

**Use Case**: Self-directed investment analysis for equity portfolios with automated revaluation capabilities.

## Tech Stack Details

- **n8n 1.x**: Workflow orchestration
- **Finnhub API**: Market data (real-time quotes, fundamentals)
- **Google Sheets API**: Data persistence & visualization
- **JavaScript ES6**: Financial calculations, array processing
- **JSON**: Data interchange format

## Limitations & Future Enhancements

**Current Limitations**:
- Single-market focus (US equities)
- Static DCF assumptions (growth rate, WACC)
- No historical backtesting
- Daily return calculation requires multi-day data

**Potential Extensions**:
- Sharpe ratio / Sortino ratio calculations
- Historical price data integration for backtesting
- Email/SMS alerts for strong signals
- Multi-currency support
- Sector allocation analysis

## Repository Structure

portfolio-intelligence-n8n/
├── Portfolio Intelligence Master.json # Main n8n workflow export
├── Portfolio_Tab.png # Portfolio holdings screenshot
├── Stock_analysis_Tab.png # Valuation analysis screenshot
├── Daily_Metrics_Tab.png # Summary metrics screenshot
└── README.md # This file


---

**Built with**: n8n • JavaScript • Financial Modeling  
**Timeline**: January 2026  
**Purpose**: Educational Purposes  
**Author**: [Hamid Urehman Vacal]

*This project demonstrates practical application of corporate finance theory (DCF valuation, WACC, terminal value) through automated data engineering and workflow design.*


### Data Pipeline Flow

