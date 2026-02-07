# Antivity Agents - Product Development Workflows

> **Curated skills collections** for different product development scenarios

## 📁 Workflows

### 1. [MVP Agent](mvp-agent/)
**14 essential skills** to launch MVP quickly

- ⚡ **Timeline**: 4-6 weeks
- 💰 **Cost**: < $50/month
- 👤 **Team**: 1-3 developers
- 🎯 **Goal**: Validate ideas as fast as possible

**Use Cases**:
- Startup MVP
- Side projects
- Proof of concept
- Quick prototypes

---

### 2. [Enterprise Agent](enterprise-agent/)
**22 professional skills** for enterprise-grade products

- 🏢 **Timeline**: 3-4 months
- 👥 **Team**: 5-20+ developers
- 🎯 **Goal**: Production-ready, scalable system
- 🔒 **Standards**: Enterprise security & compliance

**Use Cases**:
- Enterprise applications
- Mission-critical systems
- Scale-up products
- B2B SaaS platforms

---

## 🚀 Quick Start

### Choose the Right Workflow

**Choose MVP Agent if**:
- ✅ You're validating a new idea
- ✅ Small team (1-3 people)
- ✅ Need to launch quickly
- ✅ Limited budget
- ✅ Accept trade-offs on scalability

**Choose Enterprise Agent if**:
- ✅ Product needs to scale large
- ✅ Team > 5 developers
- ✅ Require high availability
- ✅ Need enterprise security
- ✅ Long-term product

---

## 📊 Comparison

| Criteria | MVP Agent | Enterprise Agent |
|----------|-----------|------------------|
| **Skills** | 14 | 22 |
| **Timeline** | 4-6 weeks | 3-4 months |
| **Team Size** | 1-3 | 5-20+ |
| **Infrastructure** | Serverless/PaaS | Kubernetes/IaC |
| **Monitoring** | Basic | Full observability |
| **Testing** | 60%+ coverage | 80%+ coverage |
| **Architecture** | Monolith | Microservices option |
| **Cost/month** | < $50 | $500-5000+ |

---

## 🎯 Migration Path

```mermaid
graph LR
    A[Idea] --> B[MVP Agent]
    B --> C{Validated?}
    C -->|Yes| D[Enterprise Agent]
    C -->|No| E[Pivot/Stop]
    D --> F[Scale]
```

**When to migrate from MVP → Enterprise?**
- 📈 User growth > 10,000
- 💰 Revenue validated
- 👥 Team expanding
- 🏢 Enterprise customers
- 🔧 Technical debt mounting

---

## 📚 Documentation

### In Repository
- [Skills Development Workflow](../../.gemini/antigravity/brain/2016cfcb-860f-45a7-bf6c-6efea2fb9936/skills_development_workflow.md) - Comprehensive guide of all 713 skills
- [Skills Catalog](../../CATALOG.md) - Complete list

### Directory Structure
```
antivity-agents/
├── mvp-agent/              # 14 MVP skills
│   ├── README.md
│   ├── brainstorming.md
│   ├── architecture.md
│   └── ...
├── enterprise-agent/       # 22 Enterprise skills
│   ├── README.md
│   ├── kubernetes-production.md
│   ├── monorepo-architect.md
│   └── ...
└── README.md              # This file
```

---

## 💡 Tips

### For MVP
1. **Focus ruthlessly** - Only build core features
2. **Use managed services** - Vercel, Supabase, Railway
3. **Ship fast** - "Done is better than perfect"
4. **Get feedback early** - Launch at 80% complete

### For Enterprise  
1. **Plan scalability** - Design for growth from day 1
2. **Automate everything** - CI/CD, testing, monitoring
3. **Document decisions** - ADRs for all major choices
4. **Security first** - Regular audits and reviews

---

## 🤝 Contributing

Want to add new skills or create new workflows?

1. Choose skills from [CATALOG.md](../../CATALOG.md)
2. Create new folder in `antivity-agents/`
3. Copy SKILL.md files and rename them
4. Create README.md following template

---

## 📞 Support

- **Issues**: GitHub Issues
- **Discussions**: GitHub Discussions
- **Docs**: [antigravity-awesome-skills](../../README.md)

---

**Created**: 2026-02-07  
**Version**: 1.0.0  
**Total Workflows**: 2  
**Source**: [antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills)
