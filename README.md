# 🚚 Smart Supply Chain Pipeline with RAG Analytics

A modern data engineering project that combines **Big Data Processing** with **AI-powered Analytics** for supply chain risk management. This system processes large-scale supply chain data using **Apache Spark** and provides intelligent insights through a **Retrieval-Augmented Generation (RAG)** system.

## 🎯 Project Overview

This project demonstrates:
- **Big Data Processing** with Apache Spark (optimized for 180MB+ datasets)
- **Vector Database** integration using ChromaDB for semantic search
- **RAG (Retrieval-Augmented Generation)** for intelligent querying
- **Interactive Dashboard** built with Streamlit
- **Real-time Risk Analytics** for supply chain management
- **Performance Optimization** with memory management and parallel processing

## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Data Source   │    │   Apache Spark   │    │   ChromaDB      │
│   (Kaggle)      │───▶│   Processing     │───▶│   Vector DB     │
│   180MB Dataset │    │   Feature Eng.   │    │   RAG System    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
                       ┌─────────────────────────────────────────┐
                       │          Streamlit Dashboard           │
                       │     Interactive Analytics & Viz        │
                       └─────────────────────────────────────────┘
```

## ✨ Features

### 🔍 **Intelligent Query System**
- Natural language queries like "high risk suppliers in Asia"
- Semantic search across 25K+ supply chain records
- Context-aware responses with similarity scoring

### 📊 **Advanced Analytics**
- **Risk Scoring**: Automated supplier risk assessment
- **Geographic Analysis**: Regional performance insights  
- **Category Performance**: Product category trends
- **Supplier Intelligence**: High-risk supplier identification

### ⚡ **Performance Optimized**
- **Spark Configuration**: 2GB memory allocation with 4-core processing
- **Vector Database**: 500MB ChromaDB with batch processing
- **Parallel Processing**: 8 partitions for optimal throughput

### 🖥️ **Interactive Dashboard**
- Real-time data visualization
- Risk management metrics
- Performance comparison charts
- Exportable insights

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Java 8+ (for Apache Spark)
- 4GB+ RAM recommended
- Kaggle account for data access

### 1. Clone & Setup
```bash
git clone https://github.com/your-username/supply_chain_pipeline.git
cd supply_chain_pipeline

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Configure Kaggle API
```bash
# Install Kaggle CLI
pip install kaggle

# Setup credentials (get from kaggle.com/account)
mkdir ~/.kaggle
# Place your kaggle.json in ~/.kaggle/
chmod 600 ~/.kaggle/kaggle.json
```

### 3. Download Data
```bash
# The pipeline will automatically download data from:
# https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis
python src/pipeline.py
```

### 4. Launch Dashboard
```bash
streamlit run src/dashboard.py
```

Navigate to `http://localhost:8501` to access the dashboard!

## 💻 Usage Examples

### Data Processing
```python
from src.pipeline import EnhancedDataPipeline

# Initialize pipeline
pipeline = EnhancedDataPipeline()

# Process with Spark (recommended for 180MB+ data)
spark_results = pipeline.process_with_enhanced_spark()

# Alternative: Process with Pandas (for comparison)
pandas_results = pipeline.process_with_pandas()
```

### RAG Queries
```python
from src.rag import EnhancedRAG

# Initialize RAG system
rag = EnhancedRAG()

# Load and process data
documents = rag.create_comprehensive_documents(df)
rag.ingest_documents_optimized(documents)

# Query examples
results = rag.query("high risk suppliers in Asia", top_k=5)
results = rag.query("delivery delays in electronics category")
results = rag.query("suppliers with profit margin above 20%")
```

### Dashboard Queries
Try these sample queries in the dashboard:
- `"high risk suppliers in Asia"`
- `"delivery performance by region"`  
- `"electronics category profit margins"`
- `"suppliers with late delivery issues"`

## 📁 Project Structure

```
supply_chain_pipeline/
├── src/
│   ├── pipeline.py          # Spark data processing pipeline
│   ├── rag.py              # RAG system implementation
│   ├── dashboard.py        # Streamlit dashboard
│   └── rag_simple.py       # Simplified RAG version
├── config/
│   └── spark_config.py     # Optimized Spark configuration
├── docker-compose.yml      # Kafka/Zookeeper services
├── requirements.txt        # Python dependencies
├── .gitignore             # Git ignore rules
└── README.md              # This file
```

## 🛠️ Technical Implementation

### Data Processing Pipeline
- **Apache Spark**: Distributed processing with 2GB memory allocation
- **Feature Engineering**: Risk scoring, profit margins, delivery analytics
- **Performance Monitoring**: Memory usage and processing speed tracking

### RAG System
- **ChromaDB**: Vector database with persistent storage
- **Sentence Transformers**: all-MiniLM-L6-v2 for embeddings
- **Semantic Search**: Distance-based similarity matching
- **Batch Processing**: Optimized for 25K+ documents

### Dashboard Features
- **Streamlit**: Interactive web application
- **Plotly**: Dynamic visualizations
- **Real-time Queries**: Live RAG system integration

## 📊 Performance Metrics

| Component | Metric | Performance |
|-----------|---------|-------------|
| **Spark Processing** | 180MB Dataset | ~30-45 seconds |
| **RAG Ingestion** | 25K Documents | ~200 docs/second |
| **Query Response** | Semantic Search | <2 seconds |
| **Memory Usage** | Total System | ~2.5GB peak |

## 🐳 Docker Support

Launch supporting services:
```bash
docker-compose up -d  # Starts Kafka + Zookeeper
```

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- **DataCo**: For providing the comprehensive supply chain dataset
- **Apache Spark**: For distributed computing capabilities
- **ChromaDB**: For vector database functionality
- **Hugging Face**: For pre-trained embedding models

## 🔗 Dataset

This project uses the [DataCo Smart Supply Chain Dataset](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis):
- **Size**: 180MB, 180K+ records
- **Features**: 53 columns covering orders, products, customers, shipping
- **Business Domain**: E-commerce supply chain management
- **Use Case**: Risk analysis and performance optimization

## 📈 Future Enhancements

- [ ] Real-time streaming with Kafka integration
- [ ] Machine learning models for demand forecasting
- [ ] Advanced alerting system for supply chain disruptions  
- [ ] Multi-tenant dashboard with role-based access
- [ ] Integration with external APIs (weather, traffic, etc.)
- [ ] Advanced visualization with geographic mapping

---

**Built with ❤️ for modern data engineering and AI-powered analytics**
