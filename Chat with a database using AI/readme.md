# Chat with a Database using AI 🤖💬

**Created by:** [David Roberts](https://n8n.io/creators/davidn8n/)  
**Import URL:** 
```
https://raw.githubusercontent.com/silham/n8n/refs/heads/main/Chat%20with%20a%20database%20using%20AI/workflow.json
```
**Complexity:** 🟡 Intermediate  
**Category:** AI & Data Processing

## 📋 Overview

This workflow creates an intelligent chat interface that allows you to interact with your database using natural language. Ask questions about your data, request table information, or query specific records - all through a conversational AI assistant powered by OpenAI's GPT models.

## ✨ Features

- 💬 **Natural Language Queries**: Ask questions in plain English
- 🗄️ **Database Integration**: Works with PostgreSQL (easily adaptable to MySQL/SQLite)
- 🧠 **AI-Powered**: Uses OpenAI GPT-4o-mini for intelligent query interpretation
- 💾 **Memory Support**: Remembers conversation context for follow-up questions
- 🔧 **Easy Setup**: Minimal configuration required
- 📊 **Flexible Queries**: Handle both simple and complex database operations

## 🏗️ Workflow Structure

```
Chat Trigger → AI Agent → PostgreSQL Tool
              ↗        ↘
    OpenAI Model    Simple Memory
```

### Key Components:

1. **Chat Trigger**: Receives user messages through n8n's chat interface
2. **AI Agent**: Orchestrates the conversation and tool usage
3. **OpenAI Chat Model**: Processes natural language and generates SQL
4. **PostgreSQL Tool**: Executes database queries
5. **Simple Memory**: Maintains conversation context

## 🚀 Quick Start

### Try It Out

1. Import this workflow into your n8n instance
2. Configure the required credentials (see setup below)
3. Click the **'chat'** button at the bottom of the canvas
4. Try asking: _"Which tables are available?"_

## ⚙️ Setup & Configuration

### Prerequisites

- n8n instance (cloud or self-hosted)
- PostgreSQL database access
- OpenAI API account

### Required Credentials

#### 1. PostgreSQL Database
```
Host: your-postgres-host
Port: 5432 (default)
Database: your_database_name
Username: your_username
Password: your_password
SSL: Enabled (recommended)
```

#### 2. OpenAI API
```
API Key: your-openai-api-key
Organization ID: your-org-id (optional)
```

### Configuration Steps

1. **Import the Workflow**
   - Copy the workflow JSON
   - In n8n: Workflows → Import from File
   - Paste the JSON content

2. **Set Up PostgreSQL Credentials**
   - Go to Credentials → Add Credential
   - Select "PostgreSQL"
   - Enter your database connection details
   - Test the connection

3. **Configure OpenAI Credentials**
   - Go to Credentials → Add Credential
   - Select "OpenAI"
   - Enter your API key
   - Save the credential

4. **Activate the Workflow**
   - Click "Active" to enable the chat trigger
   - The workflow is now ready to use

## 💡 Usage Examples

### Basic Queries

**List Tables:**
```
"What tables are available in the database?"
"Show me all tables"
```

**Table Structure:**
```
"Describe the users table"
"What columns does the orders table have?"
```

**Data Queries:**
```
"How many users do we have?"
"Show me the top 10 customers by order value"
"Find all orders from last month"
```

### Advanced Queries

**Complex Joins:**
```
"Show me customers who haven't placed any orders"
"What's the average order value by customer segment?"
```

**Analytics:**
```
"What are our sales trends over the last 6 months?"
"Which products are performing best?"
```

## 🛠️ Customization

### Adapting to Other Databases

**For MySQL:**
1. Replace the PostgreSQL node with MySQL node
2. Update the credential configuration
3. Adjust SQL syntax if needed

**For SQLite:**
1. Replace with SQLite node
2. Configure file path for database
3. Test with sample queries

### Model Configuration

**Change AI Model:**
- In OpenAI Chat Model node
- Select from: `gpt-4o-mini`, `gpt-4o`, `gpt-3.5-turbo`
- Consider cost vs. performance trade-offs

**Memory Settings:**
- Adjust window size in Simple Memory node
- Increase for longer conversations
- Decrease to reduce token usage

## 🔧 Troubleshooting

### Common Issues

**Database Connection Failed:**
- Verify host, port, and credentials
- Check firewall settings
- Ensure database is accessible from n8n instance

**OpenAI API Errors:**
- Validate API key
- Check account billing and limits
- Verify model availability

**Chat Not Responding:**
- Ensure workflow is activated
- Check webhook URL is accessible
- Verify all nodes are properly connected

### Performance Tips

**Optimize Queries:**
- Use specific table names in questions
- Be clear about what data you want
- Avoid overly broad requests

**Token Management:**
- Monitor OpenAI usage
- Adjust memory window size
- Use shorter, focused conversations

## 🔒 Security Considerations

### Database Security
- Use read-only database user when possible
- Implement row-level security if needed
- Monitor query patterns for unusual activity

### API Security
- Rotate OpenAI API keys regularly
- Set usage limits and alerts
- Monitor for unexpected API calls

### Data Privacy
- Be aware of data sent to OpenAI
- Consider using Azure OpenAI for enterprise compliance
- Implement data masking for sensitive fields

## 📊 Use Cases

### Business Intelligence
- Executive dashboards through chat
- Ad-hoc data exploration
- Quick metric lookups

### Customer Support
- Customer account information
- Order status inquiries
- Product availability checks

### Data Analysis
- Trend analysis
- Comparative reporting
- Data quality checks

### Development & Operations
- Database schema exploration
- Performance monitoring
- Data validation

## 🚀 Advanced Features

### Custom Functions
Add custom SQL functions for specialized queries:
```sql
-- Example: Customer lifetime value
CREATE OR REPLACE FUNCTION customer_ltv(customer_id INT)
RETURNS DECIMAL AS $$
-- Function logic here
$$ LANGUAGE plpgsql;
```

### Query Templates
Pre-define common query patterns:
- Monthly sales reports
- Customer segmentation
- Inventory levels
- Performance metrics

## 📈 Monitoring & Analytics

### Usage Tracking
- Monitor chat interactions
- Track query performance
- Analyze common question patterns

### Cost Management
- Track OpenAI API usage
- Set up billing alerts
- Optimize model selection

## 🤝 Contributing

Found an improvement or bug? Contributions welcome!

1. Test your changes thoroughly
2. Update documentation
3. Submit detailed pull request

## 📚 Related Resources

- [n8n AI Documentation](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

## 📄 License

MIT License - Feel free to modify and distribute.

---

**💡 Pro Tip:** Start with simple questions to understand your data structure, then gradually build up to more complex analytical queries!