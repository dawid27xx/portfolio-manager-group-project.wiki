# Endpoints

## User Routes

- GET /auth/users -> gets all users
- POST /auth/register -> registers a user
- POST /auth/logi -> logs in the user

## UserPortfolio Routes

- GET /userportfolio/userportfolio -> Lists all current user portfolios
- POST /userportfolio/userportfolio -> Adds user portfolio

## Transaction Routes

- POST /transaction/transaction -> Creates a transaction; only used internally
- GET /transaction/transaction -> Lists all current user transactions
- GET /transaction/transactionByPortfolio/:portfolio_id -> Lists all current user transactions for a specific portfolio
- GET /transaction/transactionByAsset/:portfolio_asset_id -> Lists all current user transactions for a specific asset

## Portfolio Routes

- GET /portfolio/portfolio -> Lists all current user portfolios
- GET /portfolio/assets/:portfolio_id -> Get all assets in a user's portfolio 
- POST /portfolio/portfolio -> adds a portfolio
- POST /portfolio/asset -> adds an asset to a portfolio
- PATCH /portfolio/asset -> buy or sell order

## PortfolioAsset Routes

- GET /portfolioAsset/portfolioAsset -> List all portfolio assets
- POST /portfolioAsset/portfolioAsset -> Add a portfolio asset
- DELETE /portfolioAsset/portfolioAsset/:portfolio_asset_id -> deletes a portfolio asset





