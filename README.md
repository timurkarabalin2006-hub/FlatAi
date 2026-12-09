# FlatAI — AI-Sana (Dockerized)
**Team Lead:** Baygaskin Madi Dulatovich

**Онлайн-демо:** https://flatai.onrender.com

FlatAI — портал мониторинга и оценки недвижимости. Нейросеть (kaz-roberta, дообучена, ONNX int8) читает текст объявления на русском, казахском и английском и находит 10 факторов; экспертная система считает справедливую цену, диапазон ±7% и оценку сделки A–D. Стек: FastAPI, PostgreSQL, Docker, Render.

## Как запустить за 1 клик:
1. Убедитесь, что у вас установлен и запущен **Docker Desktop**.
2. Скачайте репозиторий (Code → Download ZIP) и распакуйте в любую папку или выполните `git clone`.
3. **На Windows:** Дважды кликните на файл `START_FLATAI_WINDOWS.bat`.
4. **На Mac/Linux:** Запустите `chmod +x START_FLATAI_MAC_LINUX.sh && ./START_FLATAI_MAC_LINUX.sh` или выполните `docker compose up --build` в терминале.
5. Откройте в браузере:
   - Дашборд нейронки: http://localhost:8000
   - Документация API (Swagger): http://localhost:8000/docs
