# Project Roadmap

## Completed Phases

### Phase 1: Foundation ✅
- [x] Pydantic data models (Exercise, Routine)
- [x] YAML content structure for exercises
- [x] Project setup with Poetry, pytest, ruff, mypy
- [x] Pre-commit hooks configuration

### Phase 2: Image Generation ✅
- [x] Stable Diffusion XL integration
- [x] Medical/anatomical prompt templates
- [x] CPU fallback to SD 1.5 for development
- [x] CLI tool: `physio-generate-images`
- [x] Presets: fast, quality, low_vram, cpu

### Phase 3: Content Library ✅
- [x] 50 exercises across body regions
  - Neck (10), Shoulder (10), Lower Back (10)
  - Hip (10), Ankle/Foot (10)
- [x] Standardized YAML format
- [x] Image generation prompts for all exercises

### Phase 4: AI Agent ✅
- [x] LangChain/LangGraph agent framework
- [x] Multi-provider LLM support (Gemini, OpenAI, Anthropic)
- [x] Agent tools:
  - `list_body_regions` - Available body regions
  - `search_exercises` - Find exercises by criteria
  - `get_exercise_details` - Full exercise information
  - `get_exercises_for_condition` - Condition-based search
  - `list_therapeutic_goals` - Available goals
  - `create_routine_draft` - Generate routine structure
  - `validate_routine` - Check routine validity
- [x] Interactive CLI: `physio-agent`
- [x] Multi-turn conversation support

## Upcoming Phases

### Phase 5: Frontend 🔜
- [ ] Streamlit application
- [ ] Chat panel for AI conversation
- [ ] Routine editor (drag/drop, parameter adjustment)
- [ ] Exercise manager (browse, search, view details)

### Phase 6: Database Integration
- [ ] Firestore for exercise/routine storage
- [ ] Cloud Storage for images
- [ ] Multi-tenant data model (per-physio libraries)

### Phase 7: Vector Search
- [ ] Vertex AI embeddings
- [ ] Semantic exercise search
- [ ] Similar exercise recommendations

### Phase 8: Output Generation
- [ ] WeasyPrint PDF generation
- [ ] Shareable web links
- [ ] WhatsApp-friendly format

### Phase 9: Deployment
- [ ] Cloud Run configuration
- [ ] Terraform infrastructure
- [ ] CI/CD pipeline
- [ ] Production monitoring
