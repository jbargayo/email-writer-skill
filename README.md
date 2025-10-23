# Email Writer Skill for Claude

A custom Claude skill that creates compelling marketing and ecommerce emails using proven storytelling frameworks and best practices.

## Features

- **6 Storytelling Frameworks**: PAS, AIDA, BAB, 4 Ps, QUEST, and Urgency + Scarcity
- **Character Limit Enforcement**: Automatically tracks and validates character counts for subject lines (40-50), preview text (85-100), and CTAs (20-25)
- **Brand Voice Adaptation**: Adjusts tone and style based on brand personality
- **Marketing/Ecommerce Focused**: Optimized for driving clicks and conversions
- **Structured Output**: Consistent format with Subject Line, Preview Text, Header, Body Copy, and CTA

## What's Included

### SKILL.md
Main skill file containing:
- Brand clarification workflow
- 6 storytelling frameworks with examples and use cases
- Character limit guidelines
- Writing principles for engagement
- Output formatting instructions

### references/email-best-practices.md
Comprehensive reference guide with:
- Full email examples for each framework
- Brand voice adaptation strategies
- Advanced copywriting techniques
- Power words and psychological triggers
- A/B testing frameworks
- Deliverability and spam avoidance tips
- Mobile optimization guidelines
- Legal compliance (CAN-SPAM, GDPR, CASL)
- Performance metrics and benchmarking

## Installation

### Option 1: Download Pre-Packaged Skill
1. Download the latest `email-writer.skill` file from [Releases](../../releases)
2. Open Claude (claude.ai)
3. Click the attachment/paperclip icon in the chat interface
4. Upload the `email-writer.skill` file
5. Claude will automatically install and activate the skill

### Option 2: Build from Source
If you want to modify the skill or build it yourself:

1. Clone this repository:
```bash
git clone https://github.com/yourusername/email-writer-skill.git
cd email-writer-skill
```

2. Package the skill using Claude's package script:
```bash
python package_skill.py ./email-writer ./builds
```

3. Upload the generated `builds/email-writer.skill` file to Claude

## Usage

Once installed, simply ask Claude to write emails:

**Examples:**
- "Write a promotional email for our weekend flash sale"
- "Create an email announcing our new product launch"
- "Draft a Black Friday email for our ecommerce store"

Claude will automatically:
1. Ask for brand details if not provided
2. Select the best storytelling framework
3. Create compelling copy with proper formatting
4. Include character counts to ensure compliance

## Example Output

```
Framework: AIDA + Urgency

Subject Line: Your 25% off sale ends this Sunday [42 chars] ✓

Preview Text: Save on everything site-wide. Shop now before midnight Sunday and get free shipping too. [92 chars] ✓

Header: Don't Let This Slip Away!

Body Copy:
We're extending our biggest sale of the season through Sunday at midnight – but only for our loyal customers.

Take 25% off everything. Yes, everything. No exclusions, no fine print.

Plus, enjoy free shipping on orders over $50.

Whether you've been eyeing something special or just want to stock up on favorites, now's the time.

CTA: Shop Sale Now [14 chars] ✓
```

## Storytelling Frameworks

1. **PAS (Problem-Agitate-Solution)** - For pain point-driven marketing
2. **AIDA (Attention-Interest-Desire-Action)** - Classic marketing approach
3. **BAB (Before-After-Bridge)** - For transformation stories
4. **4 Ps (Picture-Promise-Prove-Push)** - Data-driven campaigns
5. **QUEST (Qualify-Understand-Educate-Stimulate-Transition)** - Complex products and trust-building
6. **Urgency + Scarcity** - Time-sensitive offers and limited inventory

## Customization

Feel free to fork this repository and customize the skill for your needs:

- Modify character limits in `SKILL.md`
- Add your own storytelling frameworks
- Include brand-specific guidelines
- Add custom reference documentation
- Adjust tone and style preferences

## Version History

- **v1.0** (October 2025) - Initial release
  - 6 storytelling frameworks
  - Character limit enforcement
  - Brand voice adaptation
  - Marketing/ecommerce focus

## Contributing

Contributions are welcome! If you have suggestions for improvements:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-framework`)
3. Commit your changes (`git commit -m 'Add amazing storytelling framework'`)
4. Push to the branch (`git push origin feature/amazing-framework`)
5. Open a Pull Request

## License

This skill is provided as-is for personal and commercial use. Feel free to modify and distribute.

## Support

If you encounter any issues or have questions:
- Open an issue in this repository
- Check the [Claude documentation](https://docs.claude.com) for general skill information

## Acknowledgments

Created for use with [Claude](https://claude.ai) by Anthropic.
