# PostPulse



##  Overview 

PostPulse is an AI-powered marketing platform designed for marketers, small businesses, startups, and influencers. It leverages cutting-edge AI models to automate social media content creation and provide deep insights into audience engagement and sentiment.

###  Key Features 

- **AI Content Generation**
  - Text generation for captivating post copy
  - Social media ad poster creation
  - Image-to-image transformation for product marketing
 
  
- **Audience Insights**
  - Sentiment analysis for social media comments
  - Engagement trend prediction
  - Performance analytics



## Architecture 


```
Client <-> Frontend (React) <-> Backend API (Flask) <-> AI Models (Colab+ngrok) <-> Database (MongoDB)
```

##  AI Models

### Image Generation

- **Models Evaluated**: Flux.1 [dev], SDXL, SD3.5
- **Selected Model**: Flux.1 [dev] (fine-tuned)
- **Fine-tuning Method**: LoRA via ostris/ai-toolkit
- **Features**: Both text-to-image and image-to-image generation


### Text Generation

- **Models Evaluated**: LLaMA 3.2, Mistral 7B
- **Selected Model**: LLaMA 3.2 (fine-tuned)
- **Fine-tuning Method**: Optimized with Unsloth
- **Features**: Generates engaging copy with various tones (professional, casual, persuasive, etc.)

### Sentiment Analysis

- **Model**: BERT (fine-tuned)
- **Features**: Classifies comments as positive, neutral, or negative
- **Accuracy**: 76% (outperforming RoBERTa at 62%)

### Trend Prediction

- **Model**: Prophet
- **Features**: Forecasts 5-day engagement metrics for posts
- **Metrics**: MAE: 92, RMSE: 124




### AI Models Setup

See specific README files in each model directory under the `AI` folder:

- `image_generation_models/README.md`
- `text_generation_models/README.md`
- `sentiment_analysis_models/README.md`
- `trend_prediction_models/README.md`


##  Development Workflow

1. **Data Collection & Processing**
   - Scraped Pinterest images using Apify
   - Generated textual prompts with Gemini API
   - Collected Instagram comments for sentiment analysis
   - Designed rule-based approach for trend data collection

2. **Model Training & Fine-tuning**
   - Fine-tuned Flux.1 [dev] for image generation
   - Optimized LLaMA 3.2 with Unsloth
   - Trained BERT for sentiment classification
   - Configured Prophet for trend prediction

3. **Deployment**
   - Each AI model runs in a separate Colab notebook
   - Flask APIs expose model functionality
   - ngrok tunnels make endpoints publicly accessible
   - Frontend dynamically discovers services



## Contributors

- Data Diggers Team

