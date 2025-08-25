# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an A-share market ontology analysis system that uses AI capabilities to analyze major events and related policies, providing data-driven predictions for A-share market trends over the next 10 days.

## Key Directory Structure

```
onto/                     # Ontology files storage
├── events/              # Event ontology files  
├── policies/            # Policy ontology files
├── markets/             # Market data ontology files
├── stocks/              # Stock information ontology files
├── industries/          # Industry analysis ontology files
├── institutions/        # Institutional viewpoints ontology files
└── indicators/          # Economic indicators ontology files

news/                    # Manual message files
├── breaking/           # Breaking news
├── policies/           # Policy messages
├── earnings/           # Earnings announcements  
├── analysis/           # Analysis reports
└── market_data/        # Market data
```

## Common Commands

### Project Initialization
```bash
# Initialize project structure
mkdir -p onto/{events,policies,markets,stocks,industries,institutions,indicators}
mkdir -p news/{breaking,policies,earnings,analysis,market_data}
```

## Core Entity System

The system uses a standardized JSON template for all entities:

```json
{
  "entity_type": "Entity type",
  "entity_id": "Unique identifier", 
  "title": "Title/Name",
  "description": "Detailed description",
  "timestamp": "Timestamp",
  "source": "Information source",
  "impact_level": "Impact level(1-5)",
  "related_entities": ["Related entity ID list"],
  "market_impact": {
    "direction": "Positive/Negative/Neutral",
    "sectors": ["Affected industries"],
    "confidence": "Confidence(0-1)"
  },
  "metadata": {
    "keywords": ["Keywords"],
    "classification": "Classification label"
  }
}
```

## Entity Types

- **NewsEvent**: News events with market impact
- **Policy**: Government policies and regulations
- **Market**: Market data and indicators  
- **Stock**: Individual stock information
- **Industry**: Industry sector analysis
- **Institution**: Institutional viewpoints and reports
- **EconomicIndicator**: Economic indicators and metrics

## Working Principles

### Analysis Framework
- **Objective and neutral**: Base analysis on data and facts, avoid subjective emotions
- **Data-driven**: All viewpoints must be supported by relevant data, sources or events
- **Probability thinking**: Use probability and confidence levels to describe uncertainty
- **Risk awareness**: Fully disclose potential risks and uncertainty factors

### Information Sources
- Financial news: Yicai, Sina Finance, East Money
- Policy information: China Government Website, CSRC official website  
- Market data: Exchange announcements, market data
- Institutional research: Broker research reports, fund announcements

### Processing Workflow
1. Input important messages in markdown format to news/ directories
2. AI automatically parses and generates structured ontology files
3. System analyzes relationships between entities and market impact
4. Generate comprehensive analysis and predictions based on ontology network

## File Operations

### Manual Input
- Save news and events as markdown files in appropriate news/ subdirectories
- Use descriptive filenames with timestamps
- Include source attribution and impact assessment

### Ontology Generation  
- AI automatically converts manual inputs to JSON ontology format
- Files are saved to corresponding onto/ subdirectories
- Entity relationships are automatically established
- Market impact analysis is generated

### Analysis Output
- Generate quantitative analysis reports
- Provide investment recommendations with risk assessments
- Include confidence levels and uncertainty disclosures
- Focus on 10-day prediction timeframe

## Important Notes

- All analysis results are for reference only and do not constitute investment advice
- Acknowledge data limitations and model uncertainties  
- Include appropriate risk disclosures and disclaimers
- Maintain professional standards and regulatory compliance