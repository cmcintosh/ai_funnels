# PRD-005: AI_Funnels AI Features Specification

**Document Version:** 1.0  
**Last Updated:** 2026-05-08  
**Status:** Draft  
**Author:** Product Team  

---

## 1. Executive Summary

This document defines the complete AI capabilities for AI_Funnels, including the AI Funnel Generator, AI Copywriting Assistant, Smart A/B Testing, Predictive Analytics, and Dynamic Upsell AI systems.

### Key AI Capabilities

1. **AI Funnel Generator:** Text-to-funnel generation from natural language descriptions
2. **AI Copywriting Assistant:** Headlines, CTAs, email sequences, and SEO optimization
3. **Smart A/B Testing:** AI-suggested experiments with Bayesian optimization
4. **Predictive Analytics:** Conversion forecasting and churn prediction
5. **Dynamic Upsell AI:** Real-time offer selection per visitor using behavioral signals

---

## 2. AI Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           AI SERVICE LAYER                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    AI Gateway (Fastify API)                        │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌───────────┐ │   │
│  │  │   OpenAI    │  │  Anthropic  │  │   Google    │  │  Custom   │ │   │
│  │  │   GPT-4o    │  │   Claude    │  │    Gemini   │  │   Models  │ │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └───────────┘ │   │
│  │                                                                              │
│  │  ┌─────────────────────────────────────────────────────────────────┐ │   │
│  │  │              LangChain + LangGraph Orchestration                 │ │   │
│  │  │  • Chain composition    • Multi-step reasoning                  │ │   │
│  │  │  • Tool calling         • Memory management                     │ │   │
│  │  │  • Streaming support    • Retry logic                         │ │   │
│  │  └─────────────────────────────────────────────────────────────────┘ │   │
│  │                                                                              │
│  │  ┌─────────────────────────────────────────────────────────────────┐ │   │
│  │  │              Prompt Management (Helicone/LangSmith)            │ │   │
│  │  │  • Version control      • A/B testing prompts                   │ │   │
│  │  │  • Prompt templating    • Performance analytics                │ │   │
│  │  └─────────────────────────────────────────────────────────────────┘ │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Vector Store (Pinecone/Weaviate)                  │   │
│  │  • Funnel templates    • Copy examples    • Customer feedback      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Model Selection Matrix

| Feature | Primary Model | Fallback Model | Context Window | Max Tokens |
|---------|---------------|----------------|----------------|------------|
| Funnel Generation | GPT-4o | Claude 3.5 Sonnet | 128K | 4,096 |
| Copywriting | Claude 3.5 Sonnet | GPT-4o-mini | 200K | 4,096 |
| A/B Test Analysis | Claude 3 Haiku | GPT-4o-mini | 200K | 4,096 |
| Predictive Analytics | GPT-4o | Claude 3.5 Sonnet | 128K | 4,096 |
| Real-time Upsell | Custom/Local | GPT-4o-mini | 8K | 256 |

---

## 4. AI Funnel Generator

### 4.1 Overview

Transforms natural language descriptions into complete funnel JSON structures, including pages, sections, elements, and copy.

### 4.2 API Specification

#### POST /ai/generate-funnel

**Request:**
```json
{
  "workspaceId": "ws_abc123",
  "prompt": "Create a fitness coaching funnel for busy professionals. I want an ebook lead magnet about 15-minute workouts, then a tripwire offer for a $27 workout plan, followed by a $297 group coaching upsell. Target audience is 30-50 year old office workers who want to get fit but don't have time.",
  "options": {
    "funnelType": "lead-magnet",
    "industry": "fitness",
    "tone": "professional",
    "numPages": 4,
    "includeCheckout": true,
    "targetDevice": "responsive"
  },
  "context": {
    "brandName": "FitPro Coaching",
    "primaryColor": "#FF6B35",
    "logoUrl": "https://cdn.aifunnels.io/logos/fitpro.png"
  }
}
```

**Response 202 (Accepted - Async Generation):**
```json
{
  "data": {
    "generationId": "gen_xyz789",
    "status": "generating",
    "progress": {
      "completed": 0,
      "total": 5,
      "currentStep": "analyzing_requirements",
      "estimatedSeconds": 45
    },
    "websocketUrl": "wss://api.aifunnels.io/ws/generations/gen_xyz789"
  }
}
```

**WebSocket Progress Events:**
```json
{
  "type": "progress",
  "generationId": "gen_xyz789",
  "step": "generating_pages",
  "completed": 2,
  "total": 5,
  "message": "Creating opt-in page with lead magnet..."
}
```

**Final Response (via WebSocket):**
```json
{
  "type": "complete",
  "generationId": "gen_xyz789",
  "result": {
    "funnelPreview": {
      "name": "Busy Professional Fitness System",
      "slug": "busy-pro-fitness",
      "description": "Complete funnel for fitness coaching targeting time-constrained professionals",
      "estimatedConversionRate": "12-18%"
    },
    "pages": [
      {
        "name": "Opt-in Page",
        "slug": "optin",
        "template": "lead-magnet-modern",
        "sections": [
          {
            "type": "hero",
            "elements": [
              {
                "type": "heading",
                "content": "Finally! Get Fit With Just 15 Minutes a Day",
                "level": 1,
                "style": {
                  "fontSize": "48px",
                  "color": "#FF6B35",
                  "textAlign": "center"
                }
              },
              {
                "type": "paragraph",
                "content": "The proven workout system for busy professionals who don't have time for the gym. Download your FREE guide and start transforming your fitness today."
              },
              {
                "type": "form",
                "formType": "email-capture",
                "fields": ["firstName", "email"],
                "submitButton": {
                  "text": "Send Me The Free Guide!",
                  "style": "primary"
                }
              }
            ]
          }
        ]
      },
      {
        "name": "Tripwire Page",
        "slug": "workout-plan",
        "template": "tripwire-clean",
        "price": 27.00,
        "sections": [
          {
            "type": "hero",
            "elements": [
              {
                "type": "heading",
                "content": "Your Exclusive 15-Minute Workout Plan",
                "level": 1
              },
              {
                "type": "paragraph",
                "content": "Upgrade your fitness with the complete 30-day plan. No equipment needed, just 15 minutes per day."
              }
            ]
          }
        ]
      }
    ],
    "recommendations": [
      "Add testimonial section with before/after photos",
      "Include video sales letter on tripwire page",
      "Set up email sequence for cart abandonment"
    ]
  }
}
```

### 4.3 AI Prompt Template

```typescript
// prompts/funnel-generator.txt
const FUNNEL_GENERATOR_PROMPT = `
You are an expert funnel architect for digital marketing. Your task is to generate a complete, production-ready funnel structure based on the user's requirements.

## Input Context
- Business/Brand: {{brandName}}
- Industry: {{industry}}
- Target Audience: {{audience}}
- Funnel Goal: {{goal}}
- Tone of Voice: {{tone}}
- Brand Colors: {{primaryColor}}, {{secondaryColor}}

## User Request
{{userPrompt}}

## Output Requirements
Generate a funnel with these specifications:

1. **Funnel Structure**: {{numPages}} pages in logical flow
2. **Each Page Must Include**:
   - Page name and URL slug
   - Template recommendation
   - 3-5 sections with specific elements
   - Conversion-optimized copy for all text
   - Color scheme aligned with brand
   - Mobile-responsive considerations

3. **Element Types** (use where appropriate):
   - hero, features, testimonials, pricing, cta, faq, footer
   - form, video, countdown, social-proof

4. **Copy Guidelines**:
   - Use proven copywriting formulas (AIDA, PAS, FAB)
   - Include urgency and scarcity where appropriate
   - Match the specified tone ({{tone}})
   - Avoid generic placeholder copy

5. **Technical Specifications**:
   - All colors as hex codes
   - Font sizes in px
   - Border radius for buttons: 8px
   - Section padding: 80px vertical, 24px horizontal

## Response Format
Respond with a JSON object matching the FunnelGenerationResponse schema. Do not include markdown code blocks, only valid JSON.

## Response Schema
{
  "funnelPreview": {
    "name": "string",
    "slug": "string",
    "description": "string",
    "estimatedConversionRate": "string"
  },
  "pages": [
    {
      "name": "string",
      "slug": "string",
      "template": "string",
      "sections": [
        {
          "type": "string",
          "elements": [
            {
              "type": "string",
              "content": "string",
              ...element-specific properties
            }
          ]
        }
      ]
    }
  ],
  "recommendations": ["string"]
}
`;
```

### 4.4 Implementation Notes

```typescript
// services/ai/FunnelGenerator.ts
import { OpenAI } from 'openai';
import { PromptTemplate } from '@langchain/core/prompts';
import { StructuredOutputParser } from '@langchain/core/output_parsers';

interface FunnelGeneratorOptions {
  prompt: string;
  workspaceId: string;
  options: GenerationOptions;
  context: BrandContext;
}

export class FunnelGenerator {
  private openai: OpenAI;
  private model = 'gpt-4o';
  
  async generateFunnel(options: FunnelGeneratorOptions): Promise<GenerationResult> {
    const chain = this.buildGenerationChain();
    
    const result = await chain.invoke({
      userPrompt: options.prompt,
      brandName: options.context.brandName,
      industry: options.options.industry,
      tone: options.options.tone,
      numPages: options.options.numPages,
      primaryColor: options.context.primaryColor,
    });
    
    return {
      generationId: generateUUID(),
      funnel: result.funnel,
      metadata: {
        tokensUsed: result.usage.total_tokens,
        model: this.model,
        generatedAt: new Date().toISOString(),
      }
    };
  }
  
  private buildGenerationChain() {
    const prompt = PromptTemplate.fromTemplate(FUNNEL_GENERATOR_PROMPT);
    const parser = StructuredOutputParser.fromSchema(funnelSchema);
    
    return prompt
      .pipe(this.openai.chat.completions.create({
        model: this.model,
        temperature: 0.7,
        response_format: { type: 'json_object' }
      }))
      .pipe(parser);
  }
}
```

---

## 5. AI Copywriting Assistant

### 5.1 Overview

Provides AI-powered copy generation and optimization for headlines, CTAs, email sequences, and SEO content.

### 5.2 API Endpoints

#### POST /ai/generate-headlines

**Request:**
```json
{
  "workspaceId": "ws_abc123",
  "context": {
    "productName": "15-Minute Fitness System",
    "productType": "digital-course",
    "audience": "busy professionals aged 30-50",
    "painPoint": "no time to exercise",
    "benefit": "get fit in just 15 minutes a day",
    "tone": "motivational"
  },
  "options": {
    "count": 5,
    "variations": ["urgency", "curiosity", "benefit-driven"],
    "maxLength": 80
  }
}
```

**Response:**
```json
{
  "data": {
    "headlines": [
      {
        "variant": "urgency",
        "text": "Only 15 Minutes Stand Between You and Your Best Body",
        "score": 8.7,
        "rationale": "Creates urgency while emphasizing minimal time investment",
        "emotionalTriggers": ["fear-of-missing-out", "desire-for-transformation"]
      },
      {
        "variant": "curiosity",
        "text": "The 15-Minute Secret That Busy Executives Use to Stay Fit",
        "score": 9.1,
        "rationale": "Uses curiosity gap and social proof (executives)",
        "emotionalTriggers": ["curiosity", "social-proof"]
      },
      {
        "variant": "benefit-driven",
        "text": "Transform Your Body in Just 15 Minutes a Day – No Gym Required",
        "score": 8.9,
        "rationale": "Clear benefit + removes objection (no gym)",
        "emotionalTriggers": ["desire-for-transformation", "convenience"]
      }
    ]
  }
}
```

#### POST /ai/optimize-cta

**Request:**
```json
{
  "workspaceId": "ws_abc123",
  "currentCta": "Buy Now",
  "context": {
    "pageType": "tripwire",
    "productName": "15-Minute Workout Plan",
    "price": 27,
    "audience": "busy professionals",
    "stage": "warm-prospect"
  },
  "goals": ["higher-conversion", "reduce-friction"]
}
```

**Response:**
```json
{
  "data": {
    "suggestions": [
      {
        "text": "Yes! Send Me The Plan For $27",
        "confidence": 0.92,
        "expectedLift": "+15-25%",
        "elements": {
          "agreement": "Yes!",
          "benefit": "Send Me The Plan",
          "price": "$27",
          "action": "commitment"
        }
      },
      {
        "text": "Get Instant Access – Only $27",
        "confidence": 0.88,
        "expectedLift": "+10-18%",
        "elements": {
          "urgency": "Instant",
          "scarcity": "Only",
          "price": "$27"
        }
      }
    ],
    "analysis": {
      "currentIssues": [
        "Too generic - doesn't communicate value",
        "No price anchoring",
        "Misses opportunity for micro-commitment"
      ],
      "bestPractices": [
        "Use benefit-driven language",
        "Include price to qualify clicks",
        "Create sense of ownership with 'me/my'"
      ]
    }
  }
}
```

#### POST /ai/generate-email-sequence

**Request:**
```json
{
  "workspaceId": "ws_abc123",
  "sequenceType": "cart-abandonment",
  "context": {
    "productName": "15-Minute Workout Plan",
    "productPrice": 27,
    "targetUrl": "https://checkout.aifunnels.io/...",
    "audienceSegment": "warm-prospects"
  },
  "options": {
    "emailsCount": 3,
    "sendDelay": ["1 hour", "24 hours", "72 hours"],
    "tone": "urgent-but-helpful",
    "includeUrgency": true
  }
}
```

**Response:**
```json
{
  "data": {
    "sequenceId": "seq_cart_001",
    "emails": [
      {
        "order": 1,
        "sendAfter": "1 hour",
        "subjectLine": {
          "text": "You left something behind (your fitness goals)",
          "preview": "Don't let busy be the reason you don't get fit"
        },
        "body": {
          "opening": "Hey {{firstName}},",
          "content": "I noticed you were interested in the 15-Minute Workout Plan but didn't complete your order. I get it – sometimes life interrupts...",
          "cta": {
            "text": "Complete Your Purchase",
            "url": "{{checkoutUrl}}"
          },
          "signature": "To your success,\n{{senderName}}"
        },
        "personalizationTags": ["firstName", "checkoutUrl", "senderName"]
      },
      {
        "order": 2,
        "sendAfter": "24 hours",
        "subjectLine": {
          "text": "Question about the workout plan?",
          "preview": "I'm here to help if you have any questions"
        },
        "body": {
          "opening": "Hi {{firstName}},",
          "content": "Yesterday I sent you information about the 15-Minute Workout Plan. I wanted to check if you had any questions...",
          "objectionHandling": [
            "Will 15 minutes really be enough?",
            "What if I don't have equipment?",
            "Is this too intense for beginners?"
          ],
          "cta": {
            "text": "Get Your Plan For $27",
            "url": "{{checkoutUrl}}"
          }
        }
      },
      {
        "order": 3,
        "sendAfter": "72 hours",
        "subjectLine": {
          "text": "Last chance: Workout plan closes tonight",
          "preview": "This is the last email about this – your choice"
        },
        "body": {
          "opening": "{{firstName}},",
          "content": "This is my final email about the 15-Minute Workout Plan. After tonight, I'm focusing on helping the people who took action...",
          "urgencyElement": "Offer expires in 6 hours",
          "finalCta": {
            "text": "Claim Your Spot – $27",
            "url": "{{checkoutUrl}}"
          }
        }
      }
    ],
    "overallStrategy": "Soft reminder → Objection handling → Final urgency",
    "expectedOpenRates": ["45-55%", "35-45%", "25-35%"],
    "expectedClickRates": ["8-12%", "5-8%", "10-15%"]
  }
}
```

### 5.3 Copy Prompts

```typescript
// prompts/headline-generator.txt
const HEADLINE_GENERATOR_PROMPT = `
You are an expert copywriter specializing in high-converting marketing headlines. Generate {{count}} headline variations for the following offer.

## Context
- Product/Service: {{productName}}
- Product Type: {{productType}}
- Target Audience: {{audience}}
- Primary Pain Point: {{painPoint}}
- Primary Benefit: {{benefit}}
- Tone: {{tone}}

## Required Variations
{{variations}}

## Requirements
- Maximum {{maxLength}} characters per headline
- Use proven copywriting frameworks (AIDA, PAS, FAB, BAB)
- Each headline should trigger strong emotional response
- Avoid generic or buzzword-heavy language
- Score each headline 1-10 for conversion potential

## Response Format
Return a JSON array of headline objects with these fields:
- variant: the variation type used
- text: the headline text
- score: conversion potential 1-10
- rationale: why this works
- emotionalTriggers: array of triggered emotions
`;

// prompts/cta-optimizer.txt
const CTA_OPTIMIZER_PROMPT = `
You are a CRO (Conversion Rate Optimization) specialist. Optimize the following call-to-action button based on the context provided.

## Current CTA
"{{currentCta}}"

## Context
- Page Type: {{pageType}}
- Product: {{productName}}
- Price: ${{price}}
- Audience: {{audience}}
- Funnel Stage: {{stage}}

## Optimization Goals
{{goals}}

## Provide
1. 3 improved CTA variations with confidence scores
2. Expected conversion lift for each
3. Analysis of current CTA issues
4. Best practices applied

## Response Format
Return structured JSON with suggestions array and analysis object.
`;
```

---

## 6. Smart A/B Testing

### 6.1 Overview

AI-powered experiment design, automatic winner selection using Bayesian statistics, and intelligent test suggestions.

### 6.2 API Endpoints

#### POST /ai/experiments/suggest

**Request:**
```json
{
  "workspaceId": "ws_abc123",
  "funnelId": "funnel_def456",
  "pageId": "page_ghi789",
  "focus": "conversion-rate",
  "constraints": {
    "traffic": "low",  // low/medium/high - affects test length
    "historicalData": 30  // days of data available
  }
}
```

**Response:**
```json
{
  "data": {
    "suggestions": [
      {
        "priority": "high",
        "testId": "exp_headline_001",
        "hypothesis": "Changing the headline from feature-focused to benefit-focused will increase opt-in rates by 15%",
        "variable": "hero.headline.text",
        "control": {
          "value": "15-Minute Workout System",
          "rationale": "Current: Feature-focused, describes what it is"
        },
        "variantB": {
          "value": "Get Fit in Just 15 Minutes a Day",
          "rationale": "Tests: Benefit-focused, emphasizes outcome"
        },
        "expectedImpact": "+12-18% conversion",
        "confidenceRequired": 0.95,
        "estimatedDuration": "7-10 days",
        "sampleSize": 500,
        "riskLevel": "low"
      },
      {
        "priority": "medium",
        "testId": "exp_cta_button_001",
        "hypothesis": "Adding price to CTA button will pre-qualify visitors and increase purchase intent",
        "variable": "cta.button.text",
        "control": {
          "value": "Get The Plan"
        },
        "variantB": {
          "value": "Get The Plan - $27"
        },
        "expectedImpact": "+8-12% revenue per visitor",
        "confidenceRequired": 0.95,
        "estimatedDuration": "14 days",
        "sampleSize": 800,
        "riskLevel": "low"
      }
    ],
    "insights": [
      "Your current headline scores 6.2/10 for conversion potential",
      "Your form has 3 fields – reducing to 2 could increase conversion by 8-15%",
      "Mobile visitors convert 23% lower than desktop – consider mobile-specific variant"
    ]
  }
}
```

#### POST /ai/experiments/analyze

**Request:**
```json
{
  "workspaceId": "ws_abc123",
  "experimentId": "exp_headline_001",
  "method": "bayesian",  // bayesian | frequentist
  "desiredLift": 0.15,  // minimum detectable effect
  "confidenceLevel": 0.95
}
```

**Response:**
```json
{
  "data": {
    "experimentStatus": "running",
    "daysRunning": 8,
    "totalVisitors": 1247,
    "variants": [
      {
        "name": "Control",
        "visitors": 624,
        "conversions": 68,
        "conversionRate": 0.109,
        "bayesianStats": {
          "probabilityToBeatAll": 0.12,
          "expectedLossIfChosen": 0.023,
          "credibleInterval": {
            "lower": 0.086,
            "upper": 0.134,
            "confidence": 0.95
          }
        }
      },
      {
        "name": "Variant B",
        "visitors": 623,
        "conversions": 89,
        "conversionRate": 0.143,
        "bayesianStats": {
          "probabilityToBeatAll": 0.88,
          "expectedLossIfChosen": 0.008,
          "credibleInterval": {
            "lower": 0.116,
            "upper": 0.172,
            "confidence": 0.95
          }
        }
      }
    ],
    "recommendation": {
      "action": "continue",  // continue | declare-winner | stop
      "leader": "Variant B",
      "confidence": 0.88,
      "reasoning": "Variant B showing strong performance but hasn't reached 95% confidence yet. Estimated 3-5 more days needed.",
      "projectedWinner": "Variant B",
      "projectedLift": 0.312
    },
    "autoActions": {
      "enabled": true,
      "on95Confidence": "auto-winner",
      "onNegative": "stop-after-14-days"
    }
  }
}
```

### 6.3 Bayesian Statistics Implementation

```typescript
// services/ai/BayesianAnalyzer.ts
import * as jStat from 'jstat';

interface Variant {
  name: string;
  visitors: number;
  conversions: number;
}

interface BayesianResult {
  probabilityToBeatAll: number;
  expectedLoss: number;
  credibleInterval: { lower: number; upper: number };
}

export class BayesianAnalyzer {
  private priorAlpha = 1;  // Beta(1,1) = uniform prior
  private priorBeta = 1;
  
  analyzeExperiment(variants: Variant[]): Map<string, BayesianResult> {
    const results = new Map<string, BayesianResult>();
    
    // Sample from posterior distributions
    const samples = this.generatePosteriorSamples(variants, 100000);
    
    for (const variant of variants) {
      const variantSamples = samples.get(variant.name)!;
      
      // Calculate probability this variant beats all others
      const probToBeatAll = this.calculateWinProbability(variantSamples, samples, variant.name);
      
      // Calculate expected loss if this variant is chosen as winner
      const expectedLoss = this.calculateExpectedLoss(variantSamples, samples, variant.name);
      
      // Calculate credible interval (95%)
      const ci = this.calculateCredibleInterval(variantSamples);
      
      results.set(variant.name, {
        probabilityToBeatAll: probToBeatAll,
        expectedLoss: expectedLoss,
        credibleInterval: ci
      });
    }
    
    return results;
  }
  
  private generatePosteriorSamples(variants: Variant[], nSamples: number): Map<string, number[]> {
    const samples = new Map<string, number[]>();
    
    for (const variant of variants) {
      const alpha = this.priorAlpha + variant.conversions;
      const beta = this.priorBeta + (variant.visitors - variant.conversions);
      
      // Generate samples from Beta distribution
      const variantSamples: number[] = [];
      for (let i = 0; i < nSamples; i++) {
        variantSamples.push(jStat.beta.sample(alpha, beta));
      }
      samples.set(variant.name, variantSamples);
    }
    
    return samples;
  }
  
  private calculateWinProbability(variantSamples: number[], allSamples: Map<string, number[]>, variantName: string): number {
    let wins = 0;
    const nSamples = variantSamples.length;
    
    for (let i = 0; i < nSamples; i++) {
      let isHighest = true;
      const thisValue = variantSamples[i];
      
      for (const [name, samples] of allSamples) {
        if (name !== variantName && samples[i] >= thisValue) {
          isHighest = false;
          break;
        }
      }
      
      if (isHighest) wins++;
    }
    
    return wins / nSamples;
  }
  
  private calculateExpectedLoss(variantSamples: number[], allSamples: Map<string, number[]>, variantName: string): number {
    let totalLoss = 0;
    const nSamples = variantSamples.length;
    
    for (let i = 0; i < nSamples; i++) {
      const thisValue = variantSamples[i];
      let maxOther = 0;
      
      for (const [name, samples] of allSamples) {
        if (name !== variantName) {
          maxOther = Math.max(maxOther, samples[i]);
        }
      }
      
      const loss = maxOther - thisValue;
      totalLoss += loss > 0 ? loss : 0;
    }
    
    return totalLoss / nSamples;
  }
  
  private calculateCredibleInterval(samples: number[]): { lower: number; upper: number } {
    const sorted = [...samples].sort((a, b) => a - b);
    const lowerIndex = Math.floor(sorted.length * 0.025);
    const upperIndex = Math.floor(sorted.length * 0.975);
    
    return {
      lower: sorted[lowerIndex],
      upper: sorted[upperIndex]
    };
  }
}
```

---

## 7. Predictive Analytics

### 7.1 Overview

Machine learning models for conversion forecasting, churn prediction, and revenue optimization.

### 7.2 API Endpoints

#### GET /ai/predictions/conversion-forecast

**Request:**
```json
{
  "workspaceId": "ws_abc123",
  "funnelId": "funnel_def456",
  "forecastPeriod": 30,  // days
  "granularity": "daily",
  "includeConfidence": true
}
```

**Response:**
```json
{
  "data": {
    "forecastId": "fcst_001",
    "modelVersion": "v2.4.1",
    "trainingDataRange": "2026-02-01 to 2026-05-07",
    "overallForecast": {
      "period": "30 days",
      "predictedVisitors": 12500,
      "predictedConversions": 1875,
      "predictedRevenue": 56840.00,
      "predictedConversionRate": 0.15,
      "confidenceInterval": {
        "lower": 0.138,
        "upper": 0.162
      }
    },
    "dailyForecasts": [
      {
        "date": "2026-05-09",
        "predictedVisitors": 420,
        "predictedConversions": 63,
        "predictedRevenue": 1911.00,
        "dayOfWeek": "Saturday",
        "confidence": 0.92
      }
      // ... more days
    ],
    "trends": {
      "direction": "upward",
      "projectedGrowth": 0.12,
      "seasonality": "weekly-strong",
      "peakDays": ["Tuesday", "Wednesday"]
    },
    "recommendations": [
      "Increase ad spend on Tuesdays/Wednesdays when conversion is 22% higher",
      "Consider A/B test for weekend traffic which shows 15% lower conversion",
      "Model predicts saturation at 450 daily visitors – scale beyond that requires optimization"
    ]
  }
}
```

#### POST /ai/predictions/churn-risk

**Request:**
```json
{
  "workspaceId": "ws_abc123",
  "contactIds": ["contact_001", "contact_002", "contact_003"],
  "includeExplanations": true
}
```

**Response:**
```json
{
  "data": {
    "predictions": [
      {
        "contactId": "contact_001",
        "riskScore": 0.78,
        "riskLevel": "high",
        "probabilityChurn7Days": 0.65,
        "probabilityChurn30Days": 0.82,
        "keyFactors": [
          { "factor": "Days since last engagement", "value": 21, "impact": "high" },
          { "factor": "Email open rate trend", "value": "declining -45%", "impact": "high" },
          { "factor": "Support tickets opened", "value": 3, "impact": "medium" }
        ],
        "recommendedAction": "Send re-engagement email sequence with exclusive offer",
        "estimatedRetentionValue": 297.00
      },
      {
        "contactId": "contact_002",
        "riskScore": 0.23,
        "riskLevel": "low",
        "probabilityChurn7Days": 0.08,
        "probabilityChurn30Days": 0.15,
        "keyFactors": [
          { "factor": "Days since last engagement", "value": 2, "impact": "positive" },
          { "factor": "Feature usage", "value": "high", "impact": "positive" }
        ],
        "recommendedAction": "No action needed - monitor trends",
        "estimatedRetentionValue": 0
      }
    ],
    "segmentInsights": {
      "highRiskCount": 156,
      "mediumRiskCount": 423,
      "lowRiskCount": 1821,
      "estimatedAtRiskRevenue": 46308.00
    }
  }
}
```

### 7.3 Model Architecture

```typescript
// services/ai/PredictiveModels.ts
import * as tf from '@tensorflow/tfjs-node';

interface ConversionFeatures {
  historicalConversionRate: number;
  dayOfWeek: number;
  month: number;
  trafficSource: string;
  deviceCategory: string;
  avgOrderValue: number;
  adSpend: number;
  emailListSize: number;
  daysSinceLastCampaign: number;
}

export class ConversionForecaster {
  private model: tf.LayersModel;
  
  async loadModel(): Promise<void> {
    this.model = await tf.loadLayersModel('file://models/conversion-forecast/model.json');
  }
  
  async predict(features: ConversionFeatures[]): Promise<number[]> {
    const tensor = this.preprocessFeatures(features);
    const prediction = this.model.predict(tensor) as tf.Tensor;
    const values = await prediction.array() as number[][];
    return values.map(v => v[0]);
  }
  
  private preprocessFeatures(features: ConversionFeatures[]): tf.Tensor {
    // Normalize and encode features
    const processed = features.map(f => [
      f.historicalConversionRate,
      f.dayOfWeek / 7,  // Normalize
      f.month / 12,
      this.encodeTrafficSource(f.trafficSource),
      this.encodeDevice(f.deviceCategory),
      f.avgOrderValue / 1000,  // Normalize
      f.adSpend / 10000,
      Math.log(f.emailListSize + 1),  // Log transform
      f.daysSinceLastCampaign / 30
    ]);
    
    return tf.tensor2d(processed);
  }
  
  private encodeTrafficSource(source: string): number {
    const mapping: Record<string, number> = {
      'organic': 0,
      'paid': 1,
      'email': 2,
      'social': 3,
      'referral': 4
    };
    return mapping[source] ?? 0;
  }
  
  private encodeDevice(device: string): number {
    const mapping: Record<string, number> = {
      'desktop': 0,
      'mobile': 1,
      'tablet': 2
    };
    return mapping[device] ?? 0;
  }
}

// Churn prediction using gradient boosted trees
export class ChurnPredictor {
  async predictChurnRisk(contacts: Contact[]): Promise<ChurnPrediction[]> {
    const features = contacts.map(c => this.extractFeatures(c));
    
    // Call to Python microservice with XGBoost model
    const response = await fetch('http://ml-service:5000/predict/churn', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ features })
    });
    
    return response.json();
  }
  
  private extractFeatures(contact: Contact): ChurnFeatures {
    const last30Days = this.getLast30DaysEvents(contact.id);
    
    return {
      daysSinceSignup: this.daysSince(contact.createdAt),
      daysSinceLastLogin: this.daysSince(contact.lastLoginAt),
      daysSinceLastPurchase: this.daysSince(contact.lastPurchaseAt),
      totalPurchases: contact.purchaseCount,
      totalRevenue: contact.lifetimeValue,
      avgDaysBetweenPurchases: this.calculateAvgPurchaseInterval(contact),
      emailOpenRate7d: this.calculateEmailOpenRate(last30Days),
      supportTicketsPerMonth: contact.supportTickets / this.monthsSinceSignup(contact),
      pagesVisited7d: last30Days.filter(e => e.type === 'page_view').length,
      featuresUsed: new Set(last30Days.map(e => e.feature)).size
    };
  }
}
```

---

## 8. Dynamic Upsell AI

### 8.1 Overview

Real-time offer selection system that selects optimal upsells based on visitor behavior, demographics, and ML predictions.

### 8.2 API Endpoints

#### POST /ai/upsell/select

**Request:**
```json
{
  "workspaceId": "ws_abc123",
  "visitorId": "visitor_xyz789",
  "sessionId": "session_abc123",
  "funnelId": "funnel_def456",
  "products": [
    { "id": "prod_001", "name": "Workout Plan", "price": 27 },
    { "id": "prod_002", "name": "Meal Prep Guide", "price": 37 },
    { "id": "prod_003", "name": "Coaching Call", "price": 147 }
  ],
  "visitorContext": {
    "initialProduct": "prod_001",
    "timeOnPage": 124,
    "scrollDepth": 0.85,
    "deviceType": "mobile",
    "referrerCategory": "social",
    "geo": {
      "country": "US",
      "region": "CA"
    },
    "historicalData": {
      "isReturningVisitor": true,
      "previousPurchases": [],
      "emailEngagement": "high"
    }
  }
}
```

**Response:**
```json
{
  "data": {
    "selectionId": "sel_001",
    "decisionTimestamp": "2026-05-08T18:45:12.347Z",
    "latency_ms": 45,
    "selectedOffer": {
      "productId": "prod_003",
      "productName": "Coaching Call",
      "price": 147,
      "presentation": "one-click-upsell",
      "headline": "Fast Track Your Results",
      "subheadline": "Add a 1-on-1 coaching call and get a personalized plan for your goals",
      "priceDisplay": "$147",
      "originalPrice": "Normally $297",
      "confidence": 0.73,
      "expectedConversion": 0.12,
      "expectedAovLift": 124.00
    },
    "modelVersion": "upsell-v3.2",
    "modelInputs": {
      "behavioralScore": 0.78,
      "purchaseIntent": "high",
      "priceSensitivity": "low",
      "productAffinity": {
        "prod_001": 0.45,
        "prod_002": 0.23,
        "prod_003": 0.82
      }
    },
    "fallback": {
      "triggered": false,
      "reason": null
    }
  }
}
```

#### POST /ai/upsell/train

**Request:**
```json
{
  "workspaceId": "ws_abc123",
  "trainingData": [
    {
      "visitorId": "v001",
      "features": { /* behavioral features */ },
      "offersShown": ["prod_001", "prod_002", "prod_003"],
      "offerSelected": "prod_002",
      "converted": true,
      "revenue": 37
    }
  ]
}
```

**Response:**
```json
{
  "data": {
    "modelId": "upsell_custom_001",
    "trainingStatus": "completed",
    "metrics": {
      "accuracy": 0.76,
      "precision": 0.71,
      "recall": 0.82,
      "f1Score": 0.76
    },
    "featureImportance": [
      { "feature": "scrollDepth", "importance": 0.28 },
      { "feature": "timeOnSalesPage", "importance": 0.23 },
      { "feature": "purchaseHistory", "importance": 0.19 },
      { "feature": "referrerCategory", "importance": 0.15 },
      { "feature": "deviceType", "importance": 0.08 },
      { "feature": "geo", "importance": 0.07 }
    ],
    "recommendedThresholds": {
      "highConfidence": 0.70,
      "lowConfidenceFallback": 0.40
    }
  }
}
```

### 8.3 Real-time Selection Logic

```typescript
// services/ai/UpsellSelector.ts
import { Redis } from 'ioredis';

interface VisitorSignals {
  timeOnPage: number;
  scrollDepth: number;
  mouseMovements: number;
  clickCount: number;
  referrer: string;
  deviceType: 'desktop' | 'mobile' | 'tablet';
  isReturning: boolean;
  cartValue: number;
}

interface Offer {
  productId: string;
  price: number;
  category: string;
  upsellType: 'oto1' | 'oto2' | 'downsell';
}

export class UpsellSelector {
  private redis: Redis;
  private model: tf.LayersModel;
  private cache = new Map<string, CachedSelection>();
  
  async selectOffer(
    visitorId: string,
    offers: Offer[],
    signals: VisitorSignals
  ): Promise<OfferSelection> {
    const cacheKey = this.buildCacheKey(visitorId, offers);
    const cached = this.cache.get(cacheKey);
    
    if (cached && Date.now() - cached.timestamp < 5000) {
      return cached.selection;
    }
    
    // Get visitor history from Redis
    const history = await this.getVisitorHistory(visitorId);
    
    // Build feature vector
    const features = this.buildFeatureVector(signals, history);
    
    // Score each offer
    const scores = await Promise.all(
      offers.map(async offer => ({
        offer,
        score: await this.scoreOffer(offer, features),
        confidence: 0
      }))
    );
    
    // Select highest scoring offer above threshold
    scores.sort((a, b) => b.score - a.score);
    const best = scores[0];
    
    // Check confidence threshold
    if (best.score < 0.4) {
      return {
        selectedOffer: offers[0],  // Default to first
        confidence: best.score,
        modelVersion: 'fallback',
        latency: Date.now(),
        reason: 'Low confidence - using default'
      };
    }
    
    const selection = {
      selectedOffer: best.offer,
      confidence: best.score,
      modelVersion: 'upsell-v3.2',
      latency: Date.now(),
      alternativeScores: scores.slice(1).map(s => ({
        productId: s.offer.productId,
        score: s.score
      }))
    };
    
    this.cache.set(cacheKey, { selection, timestamp: Date.now() });
    
    return selection;
  }
  
  private buildFeatureVector(signals: VisitorSignals, history: VisitorHistory): number[] {
    return [
      // Behavioral signals (normalized)
      Math.min(signals.timeOnPage / 300, 1),  // Cap at 5 min
      signals.scrollDepth,
      Math.min(signals.mouseMovements / 100, 1),
      Math.min(signals.clickCount / 20, 1),
      
      // History features
      history.totalVisits / 10,
      history.totalPurchases / 5,
      history.avgOrderValue / 500,
      history.daysSinceLastVisit / 30,
      
      // Categorical (one-hot)
      signals.deviceType === 'mobile' ? 1 : 0,
      signals.deviceType === 'tablet' ? 1 : 0,
      signals.isReturning ? 1 : 0,
      
      // Referrer category (encoded)
      this.encodeReferrer(signals.referrer),
      
      // Time features
      new Date().getHours() / 24,
      new Date().getDay() / 7
    ];
  }
  
  private async scoreOffer(offer: Offer, features: number[]): Promise<number> {
    const tensor = tf.tensor2d([features]);
    const prediction = this.model.predict(tensor) as tf.Tensor;
    const [score] = await prediction.data();
    
    // Apply offer-specific modifiers
    let adjustedScore = score;
    
    // Boost score for price-appropriate offers
    if (offer.price < features[6] * 2) {  // If offer price < 2x avg order
      adjustedScore *= 1.1;
    }
    
    // Penalty for recently viewed products
    if (await this.wasRecentlyViewed(offer.productId)) {
      adjustedScore *= 0.9;
    }
    
    return Math.min(adjustedScore, 1);
  }
  
  private async getVisitorHistory(visitorId: string): Promise<VisitorHistory> {
    const data = await this.redis.get(`visitor:${visitorId}`);
    return data ? JSON.parse(data) : {
      totalVisits: 0,
      totalPurchases: 0,
      avgOrderValue: 0,
      daysSinceLastVisit: 999
    };
  }
}
```

---

## 9. Rate Limiting & Quotas

| Feature | Free Plan | Starter | Professional | Enterprise |
|---------|-----------|---------|--------------|------------|
| Funnel Generations | 3/month | 20/month | 100/month | Unlimited |
| Headlines Generated | 20/day | 100/day | 500/day | Unlimited |
| Email Sequences | 2/month | 10/month | 50/month | Unlimited |
| A/B Test Analysis | 1 active | 3 active | 10 active | Unlimited |
| Predictions API | 100/day | 500/day | 2,500/day | Unlimited |
| Upsell Selections | 500/day | 5,000/day | 25,000/day | Unlimited |

---

## 10. Error Handling

### 10.1 AI Service Errors

```json
{
  "error": {
    "code": "AI_GENERATION_FAILED",
    "message": "AI generation timed out after 60 seconds",
    "details": {
      "generationId": "gen_xyz789",
      "model": "gpt-4o",
      "fallbackAttempted": true,
      "fallbackModel": "claude-3.5-sonnet",
      "suggestion": "Retry with simpler prompt or contact support"
    }
  }
}
```

### 10.2 Fallback Strategy

1. **Primary Failure:** Service degradation
2. **First Fallback:** Switch to backup model provider
3. **Second Fallback:** Reduce request complexity (e.g., generate fewer pages)
4. **Final Fallback:** Return cached results or error with suggestions

---

## 11. Security & Privacy

### 11.1 Data Protection
- No customer data sent to AI models
- All prompts use anonymized placeholders
- Opt-in required for AI training on user patterns
- Data retention: 90 days for AI logs

### 11.2 Prompt Injection Prevention
```typescript
function sanitizePrompt(input: string): string {
  // Remove control characters
  let cleaned = input.replace(/[\x00-\x08\x0B\x0C\x0E-\x1F\x7F]/g, '');
  
  // Limit length
  cleaned = cleaned.slice(0, 4000);
  
  // Escape special delimiters used in prompts
  cleaned = cleaned
    .replace(/\{\{/g, ' ')
    .replace(/\}\}/g, ' ')
    .replace(/```/g, '');
  
  return cleaned;
}
```

---

## 12. Monitoring & Observability

### 12.1 Key Metrics

| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| AI Response Time (p95) | < 3s | > 5s |
| Token Utilization | < 80% | > 95% |
| Generation Success Rate | > 98% | < 95% |
| Cost per Generation | - | > $0.50 |

### 12.2 Dashboards

- AI Generation Performance (latency, success rates)
- Model Usage & Costs
- Feature Adoption
- Error Rates by Service

---

## 13. Future Enhancements

- **Multi-modal AI:** Image generation for funnel graphics
- **Voice AI:** Funnel creation via voice commands
- **Auto-optimization:** AI automatically implements winning variants
- **Competitive Intelligence:** AI analyzes competitor funnels
- **Conversational AI:** Chat-based funnel builder interface
