# DBMS-PROJECT
Based on daily habit tracker
-- ENUM for habit categories
CREATE TYPE habit_category AS ENUM (
  'academics', 
  'fitness', 
  'mindfulness', 
  'deep_work', 
  'other'
);

-- PROFILES TABLE
CREATE TABLE public.profiles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID UNIQUE NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  display_name TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- HABITS TABLE
CREATE TABLE public.habits (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  category habit_category NOT NULL DEFAULT 'other',
  target_days INTEGER NOT NULL DEFAULT 30 CHECK (target_days > 0),
  deleted_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  UNIQUE(user_id, name) -- prevent duplicate habits per user
);

-- HABIT LOGS TABLE (removed redundancy risk)
CREATE TABLE public.habit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  habit_id UUID NOT NULL REFERENCES public.habits(id) ON DELETE CASCADE,
  log_date DATE NOT NULL,
  completed BOOLEAN NOT NULL DEFAULT false,
  notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  UNIQUE(habit_id, log_date)
);

-- INDEXES
CREATE INDEX idx_habits_user ON public.habits(user_id);
CREATE INDEX idx_habit_logs_habit_date ON public.habit_logs(habit_id, log_date);
CREATE INDEX idx_habit_logs_date ON public.habit_logs(log_date);

-- RLS ENABLE
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.habits ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.habit_logs ENABLE ROW LEVEL SECURITY;

-- RLS POLICIES

-- PROFILES
CREATE POLICY "profiles_select"
ON public.profiles FOR SELECT
USING (auth.uid() = user_id);

CREATE POLICY "profiles_insert"
ON public.profiles FOR INSERT
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "profiles_update"
ON public.profiles FOR UPDATE
USING (auth.uid() = user_id);

-- HABITS
CREATE POLICY "habits_select"
ON public.habits FOR SELECT
USING (auth.uid() = user_id);

CREATE POLICY "habits_insert"
ON public.habits FOR INSERT
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "habits_update"
ON public.habits FOR UPDATE
USING (auth.uid() = user_id);

CREATE POLICY "habits_delete"
ON public.habits FOR DELETE
USING (auth.uid() = user_id);

-- HABIT LOGS (via habit ownership)
CREATE POLICY "logs_select"
ON public.habit_logs FOR SELECT
USING (
  EXISTS (
    SELECT 1 FROM public.habits h
    WHERE h.id = habit_logs.habit_id
    AND h.user_id = auth.uid()
  )
);

CREATE POLICY "logs_insert"
ON public.habit_logs FOR INSERT
WITH CHECK (
  EXISTS (
    SELECT 1 FROM public.habits h
    WHERE h.id = habit_logs.habit_id
    AND h.user_id = auth.uid()
  )
);

CREATE POLICY "logs_update"
ON public.habit_logs FOR UPDATE
USING (
  EXISTS (
    SELECT 1 FROM public.habits h
    WHERE h.id = habit_logs.habit_id
    AND h.user_id = auth.uid()
  )
);

CREATE POLICY "logs_delete"
ON public.habit_logs FOR DELETE
USING (
  EXISTS (
    SELECT 1 FROM public.habits h
    WHERE h.id = habit_logs.habit_id
    AND h.user_id = auth.uid()
  )
);

-- FUNCTION: AUTO UPDATE TIMESTAMP
CREATE OR REPLACE FUNCTION public.update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- TRIGGERS
CREATE TRIGGER update_profiles_updated_at
BEFORE UPDATE ON public.profiles
FOR EACH ROW EXECUTE FUNCTION public.update_updated_at_column();

CREATE TRIGGER update_habits_updated_at
BEFORE UPDATE ON public.habits
FOR EACH ROW EXECUTE FUNCTION public.update_updated_at_column();

-- FUNCTION: AUTO CREATE PROFILE
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.profiles (user_id, display_name)
  VALUES (NEW.id, NEW.raw_user_meta_data->>'display_name');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
AFTER INSERT ON auth.users
FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();

--------------------------------------------------
-- 🔥 STORED PROCEDURES / FUNCTIONS (NEW)
--------------------------------------------------

-- 1. MARK HABIT COMPLETE (UPSERT)
CREATE OR REPLACE FUNCTION public.mark_habit_complete(
  p_habit_id UUID,
  p_date DATE
)
RETURNS VOID AS $$
BEGIN
  INSERT INTO public.habit_logs (habit_id, log_date, completed)
  VALUES (p_habit_id, p_date, true)
  ON CONFLICT (habit_id, log_date)
  DO UPDATE SET completed = true;
END;
$$ LANGUAGE plpgsql;

-- 2. UNMARK HABIT
CREATE OR REPLACE FUNCTION public.unmark_habit(
  p_habit_id UUID,
  p_date DATE
)
RETURNS VOID AS $$
BEGIN
  UPDATE public.habit_logs
  SET completed = false
  WHERE habit_id = p_habit_id
  AND log_date = p_date;
END;
$$ LANGUAGE plpgsql;

-- 3. GET COMPLETION %
CREATE OR REPLACE FUNCTION public.get_completion_rate(
  p_habit_id UUID
)
RETURNS NUMERIC AS $$
DECLARE
  total INT;
  done INT;
BEGIN
  SELECT COUNT(*) INTO total
  FROM public.habit_logs
  WHERE habit_id = p_habit_id;

  SELECT COUNT(*) INTO done
  FROM public.habit_logs
  WHERE habit_id = p_habit_id AND completed = true;

  IF total = 0 THEN
    RETURN 0;
  END IF;

  RETURN (done::NUMERIC / total) * 100;
END;
$$ LANGUAGE plpgsql;

-- 4. GET CURRENT STREAK 🔥
CREATE OR REPLACE FUNCTION public.get_current_streak(
  p_habit_id UUID
)
RETURNS INT AS $$
DECLARE
  streak INT := 0;
BEGIN
  SELECT COUNT(*) INTO streak
  FROM (
    SELECT log_date,
           log_date - ROW_NUMBER() OVER (ORDER BY log_date) AS grp
    FROM public.habit_logs
    WHERE habit_id = p_habit_id
    AND completed = true
  ) t
  GROUP BY grp
  ORDER BY MAX(log_date) DESC
  LIMIT 1;

  RETURN COALESCE(streak, 0);
END;
$$ LANGUAGE plpgsql;

-- 5. SOFT DELETE HABIT
CREATE OR REPLACE FUNCTION public.soft_delete_habit(
  p_habit_id UUID
)
RETURNS VOID AS $$
BEGIN
  UPDATE public.habits
  SET deleted_at = now()
  WHERE id = p_habit_id;
END;
$$ LANGUAGE plpgsql;
