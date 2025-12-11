# API Integration Guide

## Overview
HealthPal integrates with two external APIs to enhance healthcare services:
1. **disease.sh API** - Real-time health alerts and disease statistics
2. **LibreTranslate API** - Medical text translation for multilingual support

## External APIs

### 1. disease.sh API
**Purpose**: Fetch global and country-specific health data for alerts

**Base URL**: `https://disease.sh/v3/covid-19`

**Rate Limits**: 
- Free tier: 100 requests per hour
- No API key required (public API)

**Supported Endpoints from disease.sh**:
- `/all` - Global statistics
- `/countries/{country}` - Country-specific data
- `/historical/{country}` - Historical data
- `/vaccine` - Vaccine coverage data

### 2. LibreTranslate API
**Purpose**: Translate medical terms, symptoms, and patient communications

**Base URL**: `https://libretranslate.com` (or self-hosted instance)

**Rate Limits**: 
- Public instance: Limited requests
- Self-hosted: No limits

**Supported Languages**: 50+ languages including Arabic, Spanish, French, etc.

## Implementation Details

### Health Alerts Integration (disease.sh)

#### Service Implementation
```typescript
// src/health_alerts/health-alerts.service.ts
import { Injectable, HttpService } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { HealthAlert } from './entities/health-alert.entity';
import { AxiosResponse } from 'axios';
import { Observable } from 'rxjs';
import { map } from 'rxjs/operators';

@Injectable()
export class HealthAlertsService {
  private readonly DISEASE_API_BASE = 'https://disease.sh/v3/covid-19';

  constructor(
    @InjectRepository(HealthAlert)
    private healthAlertRepository: Repository<HealthAlert>,
    private httpService: HttpService,
  ) {}

  /**
   * Fetch health data for a specific country
   * Endpoint: POST /health-alerts/sync/:medical_id/:country
   */
  async syncCountryHealthData(
    medicalNgoId: number,
    country: string,
  ): Promise<HealthAlert> {
    try {
      // Fetch data from disease.sh API
      const apiUrl = `${this.DISEASE_API_BASE}/countries/${country}`;
      const response = await this.httpService.get(apiUrl).toPromise();

      // Create health alert entity
      const healthAlert = this.healthAlertRepository.create({
        country: response.data.country,
        cases: response.data.cases,
        deaths: response.data.deaths,
        recovered: response.data.recovered,
        active: response.data.active,
        tests: response.data.tests,
        todayCases: response.data.todayCases,
        todayDeaths: response.data.todayDeaths,
        todayRecovered: response.data.todayRecovered,
        critical: response.data.critical,
        casesPerOneMillion: response.data.casesPerOneMillion,
        deathsPerOneMillion: response.data.deathsPerOneMillion,
        testsPerOneMillion: response.data.testsPerOneMillion,
        externalData: response.data, // Store complete API response
        medicalNgo: { id: medicalNgoId },
        syncedAt: new Date(),
      });

      return await this.healthAlertRepository.save(healthAlert);
    } catch (error) {
      throw new Error(`Failed to sync health data: ${error.message}`);
    }
  }

  /**
   * Get global health statistics
   * Endpoint: GET /health-alerts/global
   */
  async getGlobalHealthData(): Promise<any> {
    const apiUrl = `${this.DISEASE_API_BASE}/all`;
    const response = await this.httpService.get(apiUrl).toPromise();
    return response.data;
  }

  /**
   * Get historical data for a country
   * Endpoint: GET /health-alerts/historical/:country
   */
  async getHistoricalData(country: string, days: number = 30): Promise<any> {
    const apiUrl = `${this.DISEASE_API_BASE}/historical/${country}?lastdays=${days}`;
    const response = await this.httpService.get(apiUrl).toPromise();
    return response.data;
  }

  /**
   * Get vaccine coverage data
   * Endpoint: GET /health-alerts/vaccine
   */
  async getVaccineData(): Promise<any> {
    const apiUrl = `${this.DISEASE_API_BASE}/vaccine`;
    const response = await this.httpService.get(apiUrl).toPromise();
    return response.data;
  }
}