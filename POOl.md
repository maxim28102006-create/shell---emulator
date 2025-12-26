from datetime import datetime, date
import psycopg2
import pandas as pd


def connect_to_db():
    try:
        connection = psycopg2.connect(
            host="localhost",
            port="5432",
            database="-",
            user="-",
            password="-",
        )
        connection.set_client_encoding('UTF8')
        print("Успешное подключение к базе данных!")
        return connection

    except Exception as e:
        print(f" Ошибка подключения: {e}")
        return None

conn = connect_to_db()
cursor = conn.cursor()

query1 = "SELECT * FROM clients;"
dc = pd.read_sql_query(query1, conn)
print(dc)

query1_2 = ("SELECT c.cl_id, v.start_time, v.visit_date ,s.segment_type, s.assigned_date FROM visits v "
         "JOIN clients c ON v.cl_id = c.cl_id "
            "JOIN statuses s ON c.cl_id = s.cl_id ")
d_v_c_s = pd.read_sql_query(query1_2, conn)
# print(d_v_c_s)

# reset_query = "UPDATE clients SET status_codes = 0"
# cursor.execute(reset_query)
# conn.commit()


def is_morning_tren(time_obj):
    return time_obj.hour >= 6 and time_obj.hour <= 11

def is_evening_tren(time_obj):
    return time_obj.hour >= 18 and time_obj.hour <= 23

def is_new_person(date_str):
    date = datetime.strptime(str(date_str), '%Y-%m-%d').date()
    return date >= datetime(2024, 12, 1).date() and date <= datetime(2025, 1, 1).date()

def perm_client(date_first, date_last):
    date_first = datetime.strptime(str(date_first), '%Y-%m-%d').date()
    date_last = datetime.strptime(str(date_last), '%Y-%m-%d').date()
    return (date_first-date_last).days

def lost_client(date_last):
    date_last = datetime.strptime(str(date_last), "%Y-%m-%d").date()
    now = date(2024, 12, 4)
    return (now - date_last).days > 30

for client_id in d_v_c_s["cl_id"].unique():
    client_visits = d_v_c_s[d_v_c_s["cl_id"] == client_id]
    cnt_visits = len(client_visits)


    morning_vis = client_visits["start_time"].apply(is_morning_tren)
    cnt_morning = morning_vis.sum()

    evening_vis = client_visits["start_time"].apply(is_evening_tren)
    cnt_evening = evening_vis.sum()

    if (cnt_morning/cnt_visits) >= 0.5:
        query1_2_1 = f"""
        UPDATE clients
        SET status_codes = CONCAT(status_codes, '1')
        WHERE cl_id = {client_id}
        """
        cursor.execute(query1_2_1, (client_id,))


    if (cnt_evening/cnt_visits) >= 0.5:
        query1_2_2 = f"""
        UPDATE clients
        SET status_codes = CONCAT(status_codes, '2')
        WHERE cl_id = {client_id}
        """
        cursor.execute(query1_2_2, (client_id,))

    status = client_visits["segment_type"].iloc[0]
    date_reg = client_visits["assigned_date"].iloc[0]

    is_new = is_new_person(date_reg)

    if int(status) < 3 and is_new:
        query1_2_3 = (f"""UPDATE clients
                    SET status_codes = CONCAT(status_codes, '3')
                    WHERE cl_id = {client_id}""")
        cursor.execute(query1_2_3, (client_id,))

    client_visits = client_visits.sort_values('visit_date')
    first_vis = client_visits["visit_date"].iloc[-1]
    last_vis = client_visits["visit_date"].iloc[0]

    if perm_client(first_vis, last_vis) >= 20:
        query1_2_4 = (f"""UPDATE clients
                        SET status_codes = CONCAT(status_codes, '4')
                        WHERE cl_id = {client_id}""")
        cursor.execute(query1_2_4, (client_id, ))

    if lost_client(last_vis):
        query1_2_5 = (f"""UPDATE clients
                        SET status_codes = CONCAT(status_codes, '5')
                        WHERE cl_id = {client_id}""")
        cursor.execute(query1_2_5, (client_id, ))

conn.commit()
cursor.close()
