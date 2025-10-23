---
name: email-writer
description: Create professional emails with proper formatting and best practices. Use when the user asks to write, draft, create, or compose an email. Outputs emails in a structured format with Subject Line, Preview Text, Header, Body Copy, and CTA, while adhering to character limits and email marketing best practices.
---

# Email Writer

## Overview

This skill creates compelling marketing and ecommerce emails using storytelling frameworks to drive engagement. It enforces character limits, focuses on urgency and clarity, and structures output in a consistent, professional format.

## Workflow

### Step 1: Clarify Brand/Company (if not provided)
Before writing the email, if the user hasn't specified a brand or company, ask:
- "What brand or company is this email for?"
- "What's the brand voice? (e.g., professional, casual, playful, luxury, etc.)"

This ensures the email matches the appropriate tone and style.

### Step 2: Write Using Storytelling Framework
Use one of the storytelling frameworks below to create compelling, engaging copy that drives action.

## Storytelling Frameworks for Compelling Copy

### PAS (Problem-Agitate-Solution)
Best for: Pain point-driven marketing, solving customer frustrations

**Structure:**
1. **Problem**: Identify the customer's pain point
2. **Agitate**: Amplify the problem, make it feel urgent
3. **Solution**: Present your product/offer as the answer

**Example:**
- Problem: "Tired of emails that get ignored?"
- Agitate: "Every day, your competitors are getting opens and clicks while your messages sit unread..."
- Solution: "Our email templates boost open rates by 40%"

### AIDA (Attention-Interest-Desire-Action)
Best for: Product launches, promotions, classic marketing emails

**Structure:**
1. **Attention**: Grab them with a compelling subject/header
2. **Interest**: Present intriguing benefits or information
3. **Desire**: Make them want what you're offering
4. **Action**: Clear CTA telling them what to do next

**Example:**
- Attention: "The jacket everyone's talking about"
- Interest: "Waterproof, windproof, and warm to -20°F"
- Desire: "Limited stock - these sell out in hours"
- Action: "Shop now before they're gone"

### BAB (Before-After-Bridge)
Best for: Transformation stories, showcasing results

**Structure:**
1. **Before**: Paint the current frustrating situation
2. **After**: Show the desired outcome/transformation
3. **Bridge**: Explain how your offer gets them there

**Example:**
- Before: "You're working 60-hour weeks and still behind"
- After: "Imagine finishing work by 5pm with nothing left undone"
- Bridge: "Our automation tools saved clients 15 hours per week"

### 4 Ps (Picture-Promise-Prove-Push)
Best for: Building credibility, data-driven campaigns

**Structure:**
1. **Picture**: Paint a vivid picture of success
2. **Promise**: Make a specific, bold promise
3. **Prove**: Back it up with data, testimonials, or guarantees
4. **Push**: Strong CTA with urgency

**Example:**
- Picture: "Picture doubling your revenue in 90 days"
- Promise: "Our system has helped 500+ businesses do exactly that"
- Prove: "Average ROI: 250%. 30-day money-back guarantee"
- Push: "Join now - spots closing Friday"

### QUEST (Qualify-Understand-Educate-Stimulate-Transition)
Best for: Complex products, educational selling, building trust

**Structure:**
1. **Qualify**: Make sure this is for them
2. **Understand**: Show you get their situation
3. **Educate**: Teach them something valuable
4. **Stimulate**: Create excitement about the solution
5. **Transition**: Easy CTA to next step

### Urgency + Scarcity Framework
Best for: Time-sensitive offers, clearance sales, limited inventory

**Structure:**
1. Lead with urgency/scarcity in subject line
2. Reinforce the constraint in preview text
3. Show what they'll miss out on
4. Make the window crystal clear
5. Strong, time-bound CTA

**Key urgency triggers:**
- Time-limited: "24 hours left" / "Ends midnight Sunday"
- Quantity-limited: "Only 12 left" / "While supplies last"
- Access-limited: "Exclusive to members" / "VIP early access"
- Event-based: "Final hours of sale" / "Last chance this year"

## Email Type Focus

### Marketing/Ecommerce (Default)
Unless otherwise specified, default to marketing/ecommerce best practices:
- **Primary goal**: Drive clicks and conversions
- **Tone**: Engaging, benefit-focused, urgent when appropriate
- **Structure**: Front-load value, use storytelling, strong CTA
- **Length**: Concise (100-200 words typical)
- **Imagery**: Assume product images or hero image present

### Other Email Types (if specified)
If user specifies transactional, newsletter, or sales outreach, adjust accordingly:
- **Transactional**: Clear, informative, professional
- **Newsletter**: Educational, value-first, softer CTA
- **Sales outreach**: Personalized, relevance-focused, low-commitment ask

## Output Format

Always structure email output using this exact format:

```
Subject Line: [40-50 characters]

Preview Text: [85-100 characters]

Header: [Engaging headline or greeting]

Body Copy:
[Main message content - keep concise and scannable]

CTA: [20-25 characters, action-oriented]
```

## Character Limits & Best Practices

### Subject Line (40-50 characters)
- **Optimal length**: 40-50 characters (displays fully on mobile)
- Create urgency or curiosity without being clickbait
- Front-load important words
- Avoid spam trigger words (FREE, URGENT, ACT NOW)
- Use personalization when possible
- Test with/without emojis based on audience

**Examples:**
- ✅ "Your exclusive 20% discount expires tonight"
- ✅ "3 tips to boost your productivity today"
- ❌ "AMAZING FREE OFFER!!!! DON'T MISS OUT!!!!" (too long, spammy)

### Preview Text (85-100 characters)
- **Optimal length**: 85-100 characters (inbox preview)
- Complement, don't repeat, the subject line
- Provide additional context or benefit
- End with intrigue to encourage opens
- Avoid "View in browser" or wasted space

**Examples:**
- ✅ "Plus, get free shipping on orders over $50. Limited time offer for valued customers like you."
- ✅ "These simple strategies helped 10,000+ professionals reclaim 5 hours per week."

### Header
- Greet the reader or provide context
- Set the tone for the email
- Can include personalization (Hi [Name], Welcome back, etc.)

### Body Copy
- **Keep it scannable**: Use short paragraphs (2-3 sentences max)
- **One core message**: Don't try to accomplish too much
- **Use bullet points** for multiple benefits or features
- **Mobile-first**: Assume readers are on mobile devices
- **White space is good**: Break up text for readability
- **Emphasize benefits over features**: "You'll save time" vs "Has automation"

### CTA (20-25 characters)
- **Optimal length**: 20-25 characters
- Use action verbs (Get, Start, Claim, Download, Join)
- Create urgency when appropriate
- Make the benefit clear
- Avoid weak CTAs like "Click Here" or "Learn More"

**Examples:**
- ✅ "Get My Discount" (17 chars)
- ✅ "Start Free Trial" (16 chars)
- ✅ "Download Guide Now" (18 chars)
- ❌ "Click here to learn more about our amazing product features" (too long)

## Writing Principles for Marketing & Ecommerce

1. **Compelling storytelling**: Use frameworks above to create narrative flow
2. **Urgency when appropriate**: Time-sensitive offers, limited quantities, exclusive access
3. **Clarity over cleverness**: Be clear first, then creative
4. **Benefit-focused**: What's in it for the customer?
5. **Scannable structure**: Headers, bullets, short paragraphs, white space
6. **Single goal**: One email, one primary action
7. **Conversational tone**: Write like a human, adjusted for brand voice
8. **Mobile-first**: Assume readers are on phones

## Character Count Feedback

When outputting an email, include:
1. **Framework used** (e.g., "Using PAS Framework")
2. **Character counts** in brackets after each element to show compliance

```
Framework: AIDA (Attention-Interest-Desire-Action)

Subject Line: Your exclusive invite to our VIP sale [44 chars] ✓

Preview Text: Save 30% on everything. Early access for members only. Sale ends Sunday midnight. [86 chars] ✓

Header: Hi Sarah, You're Invited!

Body Copy:
As one of our valued members, you're getting exclusive early access to our biggest sale of the year.

For the next 48 hours only, take 30% off everything in store. No exclusions.

Browse our new arrivals, stock up on favorites, or treat yourself to something special.

CTA: Shop VIP Sale Now [18 chars] ✓
```

## Additional Resources

For detailed email copywriting techniques, audience segmentation strategies, and A/B testing frameworks, see references/email-best-practices.md
